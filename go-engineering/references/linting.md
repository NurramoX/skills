# The Enforced Linter Stack

This is the machine-readable version of every rule in the other reference files. Both `containerd` and `runc` gate every PR on `golangci-lint` (config version 2) plus `gofmt`/`gofumpt`. If your code passes this stack, it's broadly consistent with these projects. **When a guideline and the linter disagree, the linter wins** — it's what CI runs.

## How they run it

```
# containerd
make check          # runs gofmt/goimports + golangci-lint

# runc
golangci-lint run
gofmt -s -w file.go # required on every changed file; runc also uses gofumpt
```

A reasonable local pre-flight for any project adopting this:

```
gofmt -s -l .            # list files needing formatting (should be empty)
go vet ./...
golangci-lint run ./...
go test -race ./...
```

## Formatters (both)

| Tool | What it does |
|------|--------------|
| `gofmt` (`-s`) | Canonical formatting + simplifications. Non-negotiable. |
| `goimports` | Groups/sorts imports, removes unused (containerd). |
| `gofumpt` (`extra-rules: true`) | Stricter superset of gofmt (runc). |

## containerd's enabled linters

| Linter | Catches |
|--------|---------|
| `gosec` | Security issues — unsafe file modes, weak rand, command injection, integer overflow (see `security.md`). |
| `revive` | Style: `superfluous-else`, `if-return`, `empty-block`, `unreachable-code`, unused params. |
| `staticcheck` (`all`) | Broad correctness + simplification bugs. |
| `copyloopvar` | Redundant `x := x` loop-var copies on Go 1.22+ (see `concurrency.md`). |
| `depguard` | **Forbidden imports** — containerd refuses to depend on `runc`/libcontainer. |
| `forbidigo` | Forbids `regexp` (use internal `lazyregexp`). |
| `modernize` | Suggests modern Go equivalents for dated patterns. |
| `unconvert` | Unnecessary type conversions. |
| `dupword` | Duplicate words in source/comments. |
| `misspell` | Common spelling mistakes. |
| `usetesting` | Modern `testing` API (`t.TempDir`, `t.Setenv`, `t.Context` — see `testing.md`). |
| `nolintlint` | Keeps `//nolint` directives honest and specific. |

## runc's enabled linters

| Linter | Catches |
|--------|---------|
| `errorlint` | `==`/type-assert on errors instead of `errors.Is`/`errors.As`; bad `%w` usage (see `errors.md`). |
| `forbidigo` (`analyze-types: true`) | **Bans `os.Create`** and **`os.Is{Exist,NotExist,Permission,Timeout}`** (see `security.md` / `errors.md`). |
| `govet` (`nilness`) | Provably-nil dereferences and always-true/false nil comparisons. |
| `unparam` | Unused function parameters and always-same return values. |
| `unconvert` | Unnecessary type conversions. |
| `nolintlint` | Honest `//nolint` directives. |
| `std-error-handling` preset | Standard error-handling checks (e.g. unchecked errors). |

## cobra & bubbletea — additional high-value linters

These two add several checks worth knowing, especially for application code:

| Linter | Enabled by | Catches |
|--------|-----------|---------|
| `errcheck` | cobra | Unchecked returned errors (the most common real bug). |
| `gocritic` | cobra | A broad bundle of opinionated correctness/style/perf diagnostics. |
| `goconst` | both | Repeated string literals that should be a named constant. |
| `ineffassign` | cobra | Assignments whose value is never used. |
| `unused` | cobra | Unused code (the `unused` part of staticcheck). |
| `wrapcheck` | bubbletea | Errors from external packages returned without wrapping (`%w`) — enforces `errors.md`. |
| `nilerr` | bubbletea | `return nil` right after checking `err != nil` (swallowed error). |
| `noctx` | bubbletea | HTTP requests sent without a `context.Context`. |
| `exhaustive` | bubbletea | `switch` over an enum/`Msg` type that misses cases — invaluable for bubbletea's type switches. |
| `bodyclose` / `sqlclosecheck` / `rowserrcheck` | bubbletea | Unclosed HTTP response bodies, SQL rows/statements. |
| `prealloc` | bubbletea | Slices appended in a loop that could be preallocated. |
| `nakedret` | bubbletea | Naked returns in longer functions (hurts readability). |
| `nestif` | bubbletea | Deeply nested `if` blocks — refactor to guard clauses. |
| `tparallel` | bubbletea | Misuse of `t.Parallel()` in tests. |
| `godot` | bubbletea | Comments not ending in a period (doc-comment consistency). |

`gosec`, `misspell`, `unconvert`, `unparam`, `revive`, `nolintlint`, and `staticcheck` recur across all four projects — that intersection is the safe high-value core for any new Go project.

## The `//nolint` discipline

Both repos run `nolintlint`, which enforces that suppressions are *justified and specific*:

```go
foo() //nolint:gosec // G304: path is validated by securejoin above
```

- Always name the specific linter (`//nolint:gosec`, not bare `//nolint`).
- Add a reason explaining *why* the rule doesn't apply here.
- A suppression without justification is itself a lint failure. Prefer fixing the code over suppressing.

## Adopting this in a new project

A starter `.golangci.yml` (version 2) capturing the high-value, low-noise subset:

```yaml
version: "2"
formatters:
  enable: [gofmt, goimports]   # or gofumpt for stricter
linters:
  enable:
    - errorlint     # errors.Is/As + %w correctness
    - gosec         # security
    - revive        # style/guard-clause hygiene
    - unconvert
    - unparam
    - copyloopvar
    - misspell
    - nolintlint
    - usetesting
  settings:
    govet:
      enable: [nilness]
    staticcheck:
      checks: ["all"]
    forbidigo:
      analyze-types: true
      forbid:
        - pattern: ^os\.Create$           # O_TRUNC w/o O_EXCL — see security.md
          pkg: ^os$
        - pattern: ^os\.Is(Exist|NotExist|Permission|Timeout)$  # use errors.Is
          pkg: ^os$
```

Tune the `gosec` exclusions only with a written reason — containerd documents each excluded rule in-line as tech debt to revisit, not as a permanent waiver.
