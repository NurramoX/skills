---
name: go-engineering
description:
  Use when writing, reviewing, refactoring, or designing Go
  code, setting up Go linting/CI, or building a Go CLI or TUI.
metadata:
  author:
    derived from containerd, opencontainers/runc, spf13/cobra,
    charmbracelet/bubbletea, and Effective Go
  version: "1.3.1"
  date: 2026-07-22
  sources:
    - https://go.dev/doc/effective_go
    - https://github.com/containerd/containerd
    - https://github.com/opencontainers/runc
    - https://github.com/spf13/cobra
    - https://github.com/charmbracelet/bubbletea
---

# Go Engineering Practices (containerd / runc / cobra / bubbletea / Effective Go)

Production Go conventions distilled from widely-respected Go
codebases — the security-critical container runtimes
`containerd` and `runc`, the de-facto CLI framework `cobra`, and
the leading TUI framework `bubbletea` (v2) — cross-checked
against `Effective Go`. The goal is code that is **minimal, idiomatic,
safe by default, and passes the same linters these projects
enforce in CI.**

## Core philosophy (read this even if you read nothing else)

1. **Fewer abstractions and fewer dependencies, not fewer
   lines** — coupling is the real cost, duplication usually
   isn't (`references/minimalism.md`).
2. **Errors are values — handle them explicitly**, wrapped and
   inspected so they survive wrapping (`references/errors.md`).
3. **Be safe by default at every boundary** — assume paths,
   files, and inputs are attacker-controlled; the default
   standard-library call is often the _unsafe_ one
   (`references/security.md`).
4. **Make the zero value useful** and prefer composition (small
   interfaces, embedding) over inheritance-style hierarchies.
5. **Context first, cancellation always** — `ctx` is the first
   parameter; never start a goroutine you can't stop
   (`references/concurrency.md`).
6. **The linter is the source of truth.** All four projects gate
   every PR on `golangci-lint` plus `gofmt`/`gofumpt` — write
   code that passes the first time (`references/linting.md`).

## Topic reference files

Read every file matching the change you're making. Each contains
concrete rules with correct/incorrect examples.

| File                          | Use when                                                                                  | Source emphasis                                      |
| ----------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `references/minimalism.md`    | Deciding whether to add a feature, abstraction, or dependency; reviewing scope            | runc `PRINCIPLES.md`                                 |
| `references/errors.md`        | Returning, wrapping, inspecting, or defining errors                                       | Effective Go, containerd `errdefs`, runc `errorlint` |
| `references/security.md`      | **Any file, path, exec, or privilege code — read this _first_, before writing such code** | runc `forbidigo` rules, `gosec`, CVE history         |
| `references/concurrency.md`   | Goroutines, channels, `context`, locking, shared state                                    | Effective Go, containerd                             |
| `references/style-naming.md`  | Naming, formatting, control flow, interfaces, package layout                              | Effective Go, containerd `CONTRIBUTING.md`           |
| `references/testing.md`       | Writing or changing tests                                                                 | both repos, `usetesting` linter                      |
| `references/cli-cobra.md`     | Building a CLI: commands, flags, args, exit codes                                         | spf13/cobra                                          |
| `references/tui-bubbletea.md` | Building a TUI or any Elm-architecture / message-driven component                         | bubbletea v2 (`charm.land/bubbletea/v2`)             |
| `references/linting.md`       | Setting up CI/lint, or understanding why a rule exists                                    | all four `.golangci.yml` files                       |

## Reviewing a Go change

The review is complete only when every rule in each matching
reference file has been checked against the diff. While
checking:

- **Skip anything the linter enforces.** Run `golangci-lint run`
  (or `make check`) and let it report the mechanical findings;
  spend the review on what it can't see — design, coupling, API
  surface, trust boundaries.
- **The repo overrides this baseline.** A convention documented
  in the repo under review (CONTRIBUTING, lint config) wins over
  these files — e.g. runc itself disables ST1005.
- **Label each finding hard or judgement.** Security and
  error-handling rules marked _forbidden/required_ are hard
  violations; minimalism and style findings are judgement calls
  — say which.
- **Cite the rule and quote the hunk** for every finding:
  reference file + rule, plus the offending lines.
