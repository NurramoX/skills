# Style, Naming, Control Flow & Package Layout

From Effective Go and containerd's `CONTRIBUTING.md`. Most of this is enforced by `gofmt`/`gofumpt`, `revive`, and `staticcheck` — the rest is convention reviewers will hold you to.

## Formatting is mechanical — let the tools do it

- **`gofmt` is mandatory.** runc requires `gofmt -s -w` (simplify) on every changed file and goes further with `gofumpt` (a stricter superset) plus `goimports` for import grouping/ordering. Never hand-format.
- Tabs for indentation (gofmt default). No trailing whitespace; files end with a single newline.
- Opening brace stays on the same line as the statement — required by Go's semicolon-insertion rules, not a preference.

## Naming

**Packages**
- Short, lowercase, single word. **No underscores, no mixedCaps.** (`content`, not `content_store`.)
- Avoid stutter: the package name is part of every exported name. `content.Store`, not `content.ContentStore`; `ring.New`, not `ring.NewRing`.
- Don't repeat a parent directory's word in the package name.

**Identifiers**
- `MixedCaps` / `mixedCaps`, never `snake_case`.
- Exported = capitalized; unexported = lowercase. Export only what callers need (ties back to `minimalism.md`).
- Short names for short scopes (`i`, `r`, `buf`, `ctx`); descriptive names for package-level and exported symbols.
- **No `Get` prefix** on getters: the accessor for `owner` is `Owner()`, the setter is `SetOwner(v)`.
- Single-method interfaces are named *method + `-er`*: `Reader`, `Writer`, `Closer`, `Stringer`.
- Match canonical method signatures so your type composes with the stdlib: `Read(p []byte) (int, error)`, `Write`, `Close`, `String`.

## Control flow

- **Guard clauses, early return, no `else` after a return.** (`revive` flags `superfluous-else` and `if-return`.)

```go
if err != nil {
    return err
}
// happy path continues unindented
```

- `switch` instead of long `if/else` chains; cases don't fall through by default (no `break` needed). An expressionless `switch { case cond: }` is the idiomatic replacement for an if/else ladder.
- `for ... range` for iteration; use `_` to discard the key or value you don't need.
- Use the comma-ok idiom for map lookups and type assertions:

```go
if v, ok := m[key]; ok { use(v) }
s, ok := x.(string)        // safe type assertion
```

## Interfaces & composition

Interfaces are the right *sharing* mechanism — much more so than extracted shared concrete helpers. When two callers need similar behavior, give them a small interface to depend on and let the implementations stay separate and evolve independently (see "Duplication vs. coupling" in `minimalism.md`).

- **Keep interfaces small** — one or two methods is ideal. Big interfaces are hard to implement and to mock.
- **Define interfaces where they're consumed, not where the implementation lives.** The consumer declares the minimal behavior it needs; the producer just returns a concrete type.
- **Accept interfaces, return concrete types** (with judgment). Returning a concrete type gives callers the full API; accepting an interface keeps you flexible. (containerd does return interfaces for plugin/abstraction seams — use interfaces at genuine extension points, concrete types elsewhere.)
- Compose with **embedding** rather than building inheritance-style hierarchies. Embed `io.Reader`/`io.Writer` to get `io.ReadWriter`.
- **Make the zero value useful** so callers can use a type without a constructor (`bytes.Buffer`, `sync.Mutex`). Only write a `New...` constructor when construction needs real work.

## defer for cleanup

- `defer` the release right after you acquire the resource, so cleanup can't be forgotten on an error path:

```go
f, err := os.OpenFile(path, os.O_RDWR|os.O_CREATE|os.O_EXCL, 0o600)
if err != nil {
    return err
}
defer f.Close()
```

- Remember `defer` arguments are evaluated at the `defer` statement; deferred calls run LIFO. Don't put a `defer` inside a loop if it should run each iteration — that stacks them until function return.
- For `Close()` on a writer where the close error matters (it can surface a flush failure), capture it via a named return rather than dropping it.

## Comments & docs

- Default to **no comment.** Add one only when the *why* is non-obvious — a hidden constraint, an invariant, a workaround for a specific bug, behavior that would surprise a reader.
- Don't narrate *what* the code does; the code already says that. Don't reference the current PR/issue/task in comments.
- Exported symbols that need documentation get a doc comment starting with the symbol's name: `// Store provides ...`. (containerd relaxes the "every package needs a comment" rule, so don't add empty boilerplate package comments.)
- `// TODO` is not acceptable in new code (see `minimalism.md`) — finish it or open an issue, don't leave a marker.

## Package layout

containerd's directory discipline (adapt the spirit to your project):

- Root holds only build/config files — **no source files in the repo root.**
- `internal/` for packages that must **not** be importable by other modules. Use it aggressively to keep your public surface small.
- `cmd/` for `main` packages and code used only by them.
- `pkg/` for reusable non-core packages; `api/` for protobuf/service definitions.
- One package = one clear responsibility. Don't create a `utils`/`common`/`helpers` grab-bag; put the helper next to what it serves.
