# Concurrency & Context

Effective Go's guiding rule: **"Do not communicate by sharing memory; instead, share memory by communicating."** containerd and runc add hard operational rules on top: context is always propagated, and no goroutine is started that can't be stopped.

## `context.Context` is the first parameter, always

containerd threads `ctx` through essentially every core method:

```go
func (s *store) ReaderAt(ctx context.Context, desc ocispec.Descriptor) (content.ReaderAt, error)
```

Rules:
- `ctx context.Context` is the **first** argument. Never store a `Context` in a struct field — pass it explicitly.
- Propagate the *received* `ctx` into every downstream call (I/O, RPC, child goroutines). Don't fabricate `context.Background()` mid-call.
- `context.TODO()` only as a temporary marker where wiring isn't done yet — not in finished code.
- Honor cancellation: long loops and blocking operations should select on `<-ctx.Done()` and return `ctx.Err()`.
- Pass values through `context` only for request-scoped data (trace IDs, deadlines), never as a way to smuggle optional function parameters.

## Don't leak goroutines

Every goroutine needs a defined, reachable exit. A goroutine blocked forever on a channel send/receive is a leak that the runtime can't collect.

```go
// Leak — if nobody ever reads ch, this goroutine lives forever
go func() { ch <- compute() }()

// Bounded — respects cancellation
go func() {
    select {
    case ch <- compute():
    case <-ctx.Done():
    }
}()
```

- Establish *who* closes a channel (the sender, never the receiver) and *when* every goroutine returns.
- Use a `sync.WaitGroup` to join goroutines you spawned before returning, so you don't outlive your own workers.

## Prefer `errgroup` for fan-out with errors and cancellation

`golang.org/x/sync/errgroup` is the idiomatic way to run a group of goroutines, collect the first error, and cancel the rest:

```go
g, ctx := errgroup.WithContext(ctx)
for _, item := range items {
    item := item // pre-1.22 capture; unnecessary on Go 1.22+ (copyloopvar)
    g.Go(func() error {
        return process(ctx, item)
    })
}
if err := g.Wait(); err != nil {
    return err
}
```

Use `g.SetLimit(n)` to bound concurrency rather than spawning unbounded goroutines over an untrusted-size input.

## Loop variable capture (Go 1.22+)

containerd enables the `copyloopvar` linter. As of **Go 1.22** each iteration gets a fresh loop variable, so the old `x := x` shadowing trick is no longer needed and the linter flags it as redundant. On older Go, the capture is mandatory — match the module's Go version.

## Channels: pick the right shape

- **Unbuffered** channel = synchronization point (sender blocks until receiver is ready). Use for handoff/signaling.
- **Buffered** channel = decouple producer/consumer up to capacity. Size it intentionally; an arbitrary large buffer hides backpressure bugs.
- Signal completion or "done" with `chan struct{}` (zero-size) rather than `chan bool`.
- `range` over a channel until it's closed; `select` to multiplex or to add a `default`/timeout/cancellation arm.

```go
sem := make(chan struct{}, maxConcurrent) // counting semaphore
sem <- struct{}{}   // acquire
defer func() { <-sem }() // release
```

## When a mutex is the right tool

Channels aren't always the answer. For protecting a small piece of shared state (a counter, a cache map, a status field), a `sync.Mutex` is simpler and faster than a goroutine-plus-channel. Both repos use mutexes freely for this.

- Keep critical sections small; never do I/O or call out to unknown code while holding a lock.
- The zero `sync.Mutex` is ready to use — don't initialize it.
- Document the lock-ordering if you ever hold two locks, to avoid deadlock.
- `sync.Once` for one-time initialization; `atomic` types for simple counters/flags on a hot path.

## Verify with the race detector

Run concurrency-touching tests with `-race`:

```
go test -race ./...
```

Both projects run the race detector in CI. A data race is a bug even if it "works" today — `-race` is how you find the ones review misses.
