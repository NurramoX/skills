# skills

A personal collection of [Claude Code](https://claude.com/claude-code) skills.

Each subdirectory is one skill: a `SKILL.md` with YAML frontmatter (`name`,
`description`) plus any supporting reference files the skill loads on demand.

## Install

Copy or symlink the skills you want into `~/.claude/skills` (user scope) or a
project's `.claude/skills`:

```sh
# link everything into your user scope
for d in */; do ln -s "$PWD/${d%/}" ~/.claude/skills/; done

# or copy a single skill
cp -R prototype ~/.claude/skills/
```

Claude Code discovers each skill by its frontmatter and invokes it when the
task matches, or when you run `/<name>` explicitly.

## Skills

| Skill | What it does |
| --- | --- |
| `code-review` | Reviews changes since a fixed point along two axes — Standards (repo coding standards) and Spec (originating issue/PRD) — in parallel sub-agents, reported side by side. |
| `commit` | Commits the current work to git in the house style. |
| `crocs` | Locates which files handle a topic in a git repo via the `crocs` CLI, without reading them into the main context. |
| `go-engineering` | Guidance for writing, reviewing, refactoring, or designing Go code, setting up Go linting/CI, or building a Go CLI or TUI. |
| `grill-me` | A relentless interview to sharpen a plan or design. |
| `grill-with-docs` | Same relentless interview, but produces docs (ADRs and a glossary) as it goes. |
| `grilling` | Grills the user relentlessly to stress-test a plan or design before building. |
| `handoff` | Compacts the current conversation into a handoff document for another agent to pick up. |
| `implement` | Implements a piece of work based on a spec or set of tickets. |
| `prototype` | Builds a throwaway prototype to answer a design question about state, logic, or UI. |
| `research` | Investigates a question against high-trust primary sources and captures findings as Markdown in the repo. |
| `tdd` | Test-driven development — build features or fix bugs test-first (red-green-refactor). |
| `teach` | Teaches the user a new skill or concept within the workspace. |
| `writing-great-skills` | Reference for writing and editing skills well — the vocabulary and principles that make a skill predictable. |
