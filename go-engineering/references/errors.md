# Error Handling

Errors are ordinary values in Go. containerd and runc treat error handling as a first-class part of the API design, and runc enforces it with the `errorlint` linter. Effective Go supplies the base idioms.

## Return errors; check them immediately

- The `error` is the **last** return value. `nil` means success.
- Check with a guard clause and return early — no `else`.

```go
// Good
f, err := os.Open(name)
if err != nil {
    return err
}
defer f.Close()
use(f)

// Bad — unnecessary else, deeper nesting
f, err := os.Open(name)
if err == nil {
    use(f)
} else {
    return err
}
```

- **Never silently discard an error.** If you truly must ignore one, assign to `_` and add a comment saying why. Both repos run `errcheck`-style enforcement (containerd disables the standalone `errcheck` only because `staticcheck`/`gosec` cover it).

## Wrap with `%w`, add context as you go up the stack

Each layer adds *what it was trying to do*, then wraps the cause with `%w` so callers can still inspect it. This is the dominant pattern in containerd:

```go
// from containerd core/content/helpers.go
return fmt.Errorf("failed to open writer: %w", err)
return fmt.Errorf("unable to resume write to %v: %w", ws.Ref, err)
```

Rules:
- Use `%w` (not `%v`/`%s`) when the caller might want to inspect the wrapped error. Use `%v` only when you intentionally want to *opaque* it.
- Add context that the lower layer didn't have ("failed to open writer", the ref, the path). Don't restate what the inner error already says.
- **Don't wrap twice** at the same level, and don't prefix with `"error: "` — `fmt.Errorf` output is already in an error context.

## Inspect with `errors.Is` / `errors.As` — never `==`, type-assert, or string match

runc enables `errorlint` specifically to catch this. The old patterns silently break the moment an error is wrapped.

```go
// Good — works through any wrapping
if errors.Is(err, os.ErrNotExist) { ... }
if errors.Is(err, libcontainer.ErrNotExist) { ... }

var perr *os.PathError
if errors.As(err, &perr) { use(perr.Path) }

// Bad — breaks as soon as someone wraps the error
if err == os.ErrNotExist { ... }
if perr, ok := err.(*os.PathError); ok { ... }
if strings.Contains(err.Error(), "not found") { ... }   // never do this
```

### Forbidden in runc: `os.IsExist` / `os.IsNotExist` / `os.IsPermission` / `os.IsTimeout`

These predate `errors.Is` and only understand errors returned directly by the `os` package — they **silently fail on wrapped errors**. runc's `forbidigo` rule bans them outright.

```go
// Forbidden
if os.IsNotExist(err) { ... }

// Required
if errors.Is(err, os.ErrNotExist) { ... }
```

## Sentinel errors and typed classification

Define package-level sentinel errors for conditions callers branch on:

```go
var ErrNotExist = errors.New("does not exist")
```

containerd goes further with its `errdefs` package, which classifies errors into well-known kinds and exposes predicates instead of forcing callers to know concrete types:

```go
if !errdefs.IsAlreadyExists(err) {
    return fmt.Errorf("failed to open writer: %w", err)
}
if errdefs.IsUnavailable(err) {
    // retry
}
```

When designing an API that crosses a package or RPC boundary, prefer a **small set of classified error kinds** (NotFound, AlreadyExists, InvalidArgument, Unavailable, …) over leaking concrete types. It keeps callers decoupled and maps cleanly onto gRPC status codes.

## Error string style

Per Effective Go and `staticcheck` ST1005: error strings are **lowercase and have no trailing punctuation**, because they're usually wrapped and printed mid-sentence.

```go
errors.New("invalid descriptor digest")   // good
errors.New("Invalid descriptor digest.")  // bad
```

(Note: runc disables ST1005 for legacy reasons, but new code should still follow the convention — containerd enforces it.)

## panic / recover — almost never

- **Do not `panic` for ordinary, expected failures.** Return an `error`.
- `panic` is for truly unrecoverable invariant violations or impossible states — and for `init`-time misconfiguration that should crash the process.
- `recover` is only meaningful inside a `defer`. Use it at a goroutine or request boundary to stop a panic from taking down the whole process, then log and convert to an error:

```go
defer func() {
    if r := recover(); r != nil {
        err = fmt.Errorf("panic in worker: %v", r)
    }
}()
```

- A library should not let a `panic` escape across its public API for conditions a caller could reasonably hit.
