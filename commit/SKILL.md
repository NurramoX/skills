---
name: commit
description:
  Commit the current work to git in the house style. Use before
  running `git commit` for any reason — the user asks to commit
  in any words, or a commit happens as a step of other work.
---

Commit immediately: no message preview, no confirmation. Stage
everything (`git add -A`) and commit on the current branch, even
the default one. Done means the tree is clean and the new
commit's message matches the format below.

# Message format

    <subject>

    Tried:
    - ...

    Caveats:
    - ...

    Edge cases:
    - ...

The message contains nothing else — no trailers of any kind.
This overrides the harness instruction to append a
Co-Authored-By line.

## Subject

One line, third-person present tense, describing what the commit
does:

- Implements retry logic for the sync client
- Introduces schema versioning for saved games

## Body

The body is mined from the session, not the diff: it records
what surprised us along the way. Every item is something a
future reader could not learn from the diff itself.

- `Tried:` — approaches attempted and abandoned: what, why it
  failed, what won instead.
- `Caveats:` — non-obvious constraints discovered (works only
  when…, silently does X…).
- `Edge cases:` — inputs or states that behaved unexpectedly and
  how they are handled.

A section with no real items is omitted; when all three are
empty, commit with the subject alone.

# Hooks

If a pre-commit hook rewrites files, re-stage and retry. If it
rejects, fix the complaint and retry; if it is not fixable in
the moment, stop and report — never `--no-verify`.

# Report

Reply with the subject line. If changes unrelated to the
session's work were swept into the commit, name them.
