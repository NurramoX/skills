# TUI Design with Bubble Tea (The Elm Architecture)

Bubble Tea v2 (`charm.land/bubbletea/v2`) is the leading Go TUI framework. It implements **The Elm Architecture (TEA)**: a strict, message-driven loop that keeps stateful terminal UIs predictable. The discipline below applies to *any* TEA-style code, and the value-passing/immutability mindset is good Go beyond TUIs.

## The three parts

Your `Model` is a value type holding **all** application state and implementing:

```go
type Model interface {
    Init() Cmd                      // initial side effect(s), or nil
    Update(Msg) (Model, Cmd)        // event in -> new state + next side effect
    View() View                     // pure render of current state
}
```

- **Model** = the single source of truth for state. A `struct` is the usual choice.
- **Update** = the *only* place state changes. It receives a `Msg` (something that happened) and returns the next model plus an optional `Cmd`.
- **View** = a pure function of the model. Given the same model it returns the same output. No I/O, no mutation, no side effects in `View`. Render to a string, then wrap it with `tea.NewView(s)`.

```go
p := tea.NewProgram(initialModel())
if _, err := p.Run(); err != nil {
    fmt.Printf("error: %v", err)
    os.Exit(1)
}
```

## Messages describe what happened

A `Msg` is any value. Handle it with a type switch — define your own message types for your domain events:

```go
type tickMsg time.Time
type dataLoadedMsg struct{ items []Item }
type errMsg struct{ err error }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyPressMsg:
        switch msg.String() {
        case "ctrl+c", "q":
            return m, tea.Quit       // special cmd: tells the runtime to exit
        case "up":
            if m.cursor > 0 { m.cursor-- }
        }
    case dataLoadedMsg:
        m.items = msg.items
    case errMsg:
        m.err = msg.err
    }
    return m, nil
}
```

- Branch on message *type* first, then on specifics (e.g. which key). The `exhaustive` linter (which bubbletea enables) helps you handle every case of an enum-like type.
- Return `m, nil` when there's nothing more to do.

## Side effects go in Commands — never inline in Update

This is the rule people break most. **`Update` must not block** (no network calls, no file reads, no `time.Sleep`) — it runs on the event loop and blocking it freezes the UI. Push every side effect into a `Cmd`:

```go
type Cmd func() Msg   // runs concurrently; its return value is delivered back to Update
```

```go
// A command: do the slow/IO work off the loop, report the result as a Msg.
func loadData(ctx context.Context, url string) tea.Cmd {
    return func() tea.Msg {
        items, err := fetch(ctx, url)
        if err != nil {
            return errMsg{err}
        }
        return dataLoadedMsg{items}
    }
}

// Kick it off from Update (or Init) by returning the Cmd:
case startMsg:
    return m, loadData(m.ctx, m.url)
```

The runtime executes the `Cmd` in a goroutine and feeds its returned `Msg` back into `Update`. You get concurrency without touching channels or mutexes yourself.

- `tea.Batch(cmdA, cmdB)` to fire several commands at once; `tea.Sequence(...)` to run them in order.
- Recurring work (e.g. a clock) is a command that returns a message and re-schedules itself (`tea.Tick`).
- `tea.Quit` is just a built-in command — return it to exit cleanly.

## Treat the model as immutable

Because `Update` uses a **value receiver** (`func (m model) Update(...)`), you mutate a *copy* and return it. Don't hold pointers to the model elsewhere or mutate shared state from a `Cmd` — a command communicates back only by returning a `Msg`. This single-writer design is why TEA apps are race-free without locks: only the loop, via `Update`, ever writes state.

> Caveat: reference types inside the model (maps, slices) still share backing storage. Don't mutate a map from inside a `Cmd` goroutine; carry the change in a `Msg` and apply it in `Update`.

## Composition: nest models

Build big UIs from small ones. A parent model embeds child models and delegates in its own `Update`/`View`:

```go
func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    var cmd tea.Cmd
    m.list, cmd = m.list.Update(msg)   // child returns its updated self + a cmd
    return m, cmd
}
func (m model) View() tea.View {
    return tea.NewView(lipgloss.JoinVertical(lipgloss.Left, m.header, m.list.View()))
}
```

Each component owns its own state and message handling; the parent routes messages down and composes the rendered views (commonly with `lipgloss` — `charm.land/lipgloss/v2` — for layout/styling). This is the same small-pieces-composed ethos as `minimalism.md` and `style-naming.md`.

## Practical notes

- **Don't log to stdout** — the TUI owns the terminal. Use `tea.LogToFile("debug.log", "debug")` and `tail -f` it.
- **Debugging** needs headless Delve (`dlv debug --headless …`) since the app controls stdin/stdout.
- Keep `View` cheap; it can be called frequently. Do expensive formatting when state changes (in `Update`), cache the result in the model, and have `View` just emit it.
- Carry a `context.Context` in the model for cancelable commands so quitting the program also cancels in-flight work (ties to `concurrency.md`).
