# CLI Design with Cobra

`spf13/cobra` is the de-facto standard for Go CLIs (kubectl, hugo, gh, docker). These are its idioms plus the practices that keep a cobra app testable and well-behaved. Cobra's own CI enforces `gosec`, `gocritic`, `goconst`, `staticcheck`, `errcheck`, `unconvert`, `nolintlint`.

## App structure

Keep `main.go` trivial — it exists only to call into the `cmd` package:

```go
package main

import "myapp/cmd"

func main() {
    cmd.Execute()
}
```

- One command per file under `cmd/` (`root.go`, `version.go`, `add.go`, …).
- Each subcommand registers itself on its parent in `init()` via `AddCommand`. This wires the tree at compile time and avoids import cycles.
- For large apps, a subcommand can live in its own package; the parent's `init` adds it.

## Use `RunE`, not `Run`

Return errors; never call `os.Exit` deep in a command. Centralize exit handling in one place so commands stay testable.

```go
var tryCmd = &cobra.Command{
    Use:   "try",
    Short: "Try and possibly fail at something",
    RunE: func(cmd *cobra.Command, args []string) error {
        if err := someFunc(); err != nil {
            return err          // bubbles up to Execute()
        }
        return nil
    },
}

// cmd/root.go
func Execute() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)              // cobra already printed the error
    }
}
```

- `RunE`'s error propagates to `Execute()`, which is the *only* place that decides the process exit code. This makes commands unit-testable (call `RunE` directly, assert the error) and keeps exit logic in one spot.
- Reserve `Run` (no error) for commands that genuinely cannot fail.

## Silence usage on runtime errors

By default cobra prints the full usage text on *any* `RunE` error — including runtime failures where usage is just noise. Set these on the root command so usage is shown only for actual argument/flag errors:

```go
rootCmd := &cobra.Command{
    Use:           "myapp",
    SilenceUsage:  true,   // don't dump usage when RunE returns a runtime error
    SilenceErrors: true,   // we'll print the error ourselves in Execute()
}
```

Then print the error yourself once in `Execute()` (`fmt.Fprintln(os.Stderr, err)`). Cobra still validates args/flags and reports *those* errors with usage before `RunE` runs.

## Validate positional args declaratively

Set the `Args` field instead of hand-checking `len(args)` inside `RunE`:

```go
Args: cobra.ExactArgs(2)              // or NoArgs, MinimumNArgs(n), RangeArgs(min,max)
Args: cobra.MatchAll(cobra.ExactArgs(1), cobra.OnlyValidArgs)
```

For domain validation, write a `func(cmd *cobra.Command, args []string) error` and compose it with the built-ins via `MatchAll`. Validation failures become clean usage errors automatically.

## Flags

- **Persistent flags** (`cmd.PersistentFlags()`) apply to the command *and all descendants* — use for global options on the root (`--verbose`, `--config`).
- **Local flags** (`cmd.Flags()`) apply only to that command.
- Bind to a typed variable with `…VarP(&v, "name", "n", default, "usage")`; the trailing `P` adds a shorthand.
- Mark constraints declaratively rather than checking by hand:
  - `MarkFlagRequired("region")`
  - `MarkFlagsRequiredTogether("username", "password")`
  - `MarkFlagsMutuallyExclusive("json", "yaml")`
  - `MarkFlagsOneRequired("json", "yaml")`
- Repeated flags: `CountVarP` for `-vvv`-style verbosity; `StringArrayVarP`/`StringSliceVarP` for multi-value.

## Propagate context for cancellation

Wire OS-signal cancellation in once and let every command read it via `cmd.Context()`:

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
if err := rootCmd.ExecuteContext(ctx); err != nil { os.Exit(1) }

// inside any command
RunE: func(cmd *cobra.Command, args []string) error {
    return doWork(cmd.Context(), args)   // honors Ctrl-C
}
```

This is the bridge to `concurrency.md`: pass `cmd.Context()` down into all the work the command performs.

## Hooks, in order

`PersistentPreRun(E)` → `PreRun(E)` → `Run(E)` → `PostRun(E)` → `PersistentPostRun(E)`. Use the `E` variants. `Persistent*` hooks are inherited by children and are good for shared setup (config load, logger init, auth). By default only the *first* persistent hook found up the chain runs — opt into running all of them with `EnableTraverseRunHooks`.

## Keep global state minimal

Cobra's pattern of package-level `var rootCmd` and flag-bound globals is convenient but works against testability and parallel tests. Mitigations:

- Bind flags to a small config struct rather than scattered package vars.
- Put real logic in plain functions that take explicit parameters/`context`; let `RunE` be a thin adapter that reads flags and calls them. Test the functions directly.
- Avoid hidden coupling between commands through shared globals.

## Free wins worth enabling

- `Version` field on the root → `--version` flag for free.
- Cobra auto-generates `help` and shell completions (bash/zsh/fish/PowerShell) and prints "did you mean…?" suggestions on typos. Write clear `Short`/`Long`/`Example` text — that *is* your help output.
