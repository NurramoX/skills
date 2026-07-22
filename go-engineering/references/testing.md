# Testing

Both repos treat tests as part of the change, not a follow-up: runc's contributing guide says "Don't merge it unless you test it!" and requires the full suite to pass on every commit. containerd enables the `usetesting` linter to enforce modern `testing` API usage.

## Tests ship with the code

- A feature or fix is **incomplete without tests**, in the *same* change. runc requires that "after every commit the test suite should be passing" and that a revert removes the feature *and* its tests together.
- Run the whole suite before sending a PR: `go test ./...` (and `-race` for anything concurrent).

## Table-driven tests are the default

The idiomatic Go pattern, used throughout both codebases:

```go
func TestParse(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    Config
        wantErr bool
    }{
        {name: "empty", input: "", wantErr: true},
        {name: "simple", input: "a=1", want: Config{"a": "1"}},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Parse(tt.input)
            if (err != nil) != tt.wantErr {
                t.Fatalf("Parse(%q) error = %v, wantErr %v", tt.input, err, tt.wantErr)
            }
            if !tt.wantErr && !reflect.DeepEqual(got, tt.want) {
                t.Errorf("Parse(%q) = %v, want %v", tt.input, got, tt.want)
            }
        })
    }
}
```

- Name subtests with `t.Run(tt.name, ...)` so failures point at the exact case.
- Error messages follow `got X, want Y` form and include the input.
- `t.Fatalf` when continuing makes no sense (nil pointer ahead); `t.Errorf` to report and keep checking other assertions.

## Use the modern `testing` helpers (the `usetesting` linter)

containerd's `usetesting` linter flags hand-rolled equivalents. Prefer the framework:

- `t.TempDir()` instead of `os.MkdirTemp` — auto-cleaned, no `defer os.RemoveAll`.
- `t.Setenv(k, v)` instead of `os.Setenv` — auto-restored after the test.
- `t.Context()` (Go 1.24+) instead of `context.Background()` in tests — cancelled when the test ends.
- `t.Cleanup(fn)` for teardown instead of trailing `defer`s, especially in helpers.
- Mark reusable assertion helpers with `t.Helper()` so failures report the caller's line.

## Parallelism

- Call `t.Parallel()` in independent tests/subtests to speed the suite and surface hidden ordering dependencies.
- Tests that mutate global/process state (env, cwd, signals) must **not** be parallel — or must use `t.Setenv` (which forbids parallel) to stay isolated.

## Prefer real behavior over mocks

These are systems projects: they favor integration tests that exercise real code paths (real temp dirs, real processes, real cgroups in CI) over heavy mocking. Mock only at genuine external boundaries you can't run in CI. A test that mocks the thing it's supposed to verify proves nothing — runc/containerd catch real bugs precisely because the tests touch the real machinery.

- Use build tags / separate suites to gate tests needing root or special kernel features (runc builds tests with the `seccomp` tag, for example), so the default `go test` still runs for everyone.
- `testing.Short()` / `-short` to let contributors skip slow integration tests locally while CI runs the full set.

## What to test

- The error paths, not just the happy path — wrong input, missing file, cancelled context, permission denied.
- Boundaries: empty, nil, zero, max, and just-over-max sizes (ties to the input-validation rules in `security.md`).
- Concurrency-sensitive code under `go test -race`.
- For a bug fix: add a test that **fails before the fix and passes after**, so regressions are caught.
