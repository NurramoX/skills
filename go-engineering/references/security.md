# Security Guardrails (file, path, exec, privilege)

**Read this before writing any code that touches the filesystem, builds paths, execs processes, or runs privileged.** runc and containerd operate across a trust boundary — paths and files may be controlled by an adversary inside a container — so the *default* standard-library call is frequently the unsafe one. These rules come from runc's `forbidigo` config, `gosec`, and real CVEs.

## File creation: never `os.Create`

runc's `forbidigo` **forbids `os.Create` outright.** Reason (verbatim from their config):

> `os.Create` implies `O_TRUNC` without `O_CREAT|O_EXCL`, which can lead to even more severe attacks than CVE-2024-45310, where host files could be wiped. Always use `O_EXCL` or otherwise ensure we are not going to be tricked into overwriting host files.

```go
// Forbidden — truncates whatever it opens, follows symlinks
f, err := os.Create(path)

// Safe — fail if it already exists / is a symlink to a host file
f, err := os.OpenFile(path, os.O_RDWR|os.O_CREATE|os.O_EXCL, 0o600)

// If you must overwrite an existing file, do it deliberately and only
// after you've validated the target is what you expect.
f, err := os.OpenFile(path, os.O_RDWR|os.O_CREATE|os.O_TRUNC, 0o600)
```

When opening untrusted paths, also consider `O_NOFOLLOW` to refuse symlinks, and `openat2(2)` with `RESOLVE_*` flags on Linux for race-free, contained resolution.

## Path traversal: use `filepath-securejoin`, never raw `filepath.Join`

`filepath.Join("/safe/root", userInput)` does **not** keep you inside the root — `..` and absolute symlinks escape it. This class of bug is how containers break out to the host. runc depends on `github.com/cyphar/filepath-securejoin` for exactly this:

```go
import securejoin "github.com/cyphar/filepath-securejoin"

// Safe — resolves symlinks and clamps the result inside root
full, err := securejoin.SecureJoin(root, userControlledPath)

// For creating directories safely inside a root:
err := securejoin.MkdirAll(root, sub, 0o755)
```

- Treat **every** path that originates outside your process (config, API input, container spec, env) as hostile.
- Never concatenate paths with string `+` or `fmt.Sprintf`. Use `path`/`filepath` for trusted joins, `securejoin` for untrusted ones.
- Validate that a resolved path is still under the intended root *after* symlink resolution, not before.

## Command execution

- **Never build a shell command from a string with user input.** Don't shell out via `sh -c "..."` with interpolated values — that's command injection (`gosec` G204).
- Use `exec.Command(name, arg1, arg2, ...)` with separate, non-shell arguments so nothing is re-parsed.
- Validate the executable path; prefer absolute paths you control over `PATH` lookups for privileged operations.

```go
// Dangerous
exec.Command("sh", "-c", "tar xf "+userFile)

// Safe — args are passed directly, no shell
exec.Command("tar", "xf", userFile)
```

## Permissions and ownership

- Create files/dirs with the **least permission** that works — `0o600` for secrets, `0o644`/`0o755` only when others genuinely need access. (`gosec` G301/G302/G306 flag overly-broad modes.)
- `os.OpenFile`/`os.Mkdir` modes are masked by `umask`; don't rely on the mode alone for security on a shared path — set it explicitly and verify if it matters.
- Be deliberate about `chmod`/`chown` on paths that could be swapped for a symlink between check and use (TOCTOU).

## Cryptography and randomness

- Use `crypto/rand`, **never `math/rand`**, for tokens, keys, nonces, IDs, or anything security-sensitive (`gosec` G404).
- Don't hardcode credentials or keys (`gosec` G101). Read them from the environment, a file, or a secrets manager.
- For TLS, don't set `InsecureSkipVerify: true` outside tests, and don't pin to weak/old protocol versions (`gosec` G402).

## Integers, sizes, and untrusted input

- Validate lengths/sizes from untrusted sources before allocating or slicing. Watch integer conversions that can overflow or wrap (`gosec` G115) — e.g. narrowing an attacker-supplied `int64` to `int32`.
- Bound-check before indexing/slicing data you didn't produce.

## TOCTOU (time-of-check / time-of-use)

The gap between "stat the path" and "open the path" is exploitable when an adversary can replace the path with a symlink in between. Prefer **operating on file descriptors** (`*at` syscalls: `openat`, `mkdirat`, `fstatat`) and the `O_NOFOLLOW`/`openat2` resolution flags so the check and the use refer to the *same* object.

## Checklist before merging filesystem/exec code

1. Did I avoid `os.Create`? Am I using `O_EXCL` (or a deliberate, validated `O_TRUNC`)?
2. Is every untrusted path run through `securejoin`, not raw `filepath.Join`?
3. Is there any shell interpolation? (There should be none.)
4. Are permissions the minimum necessary?
5. Is randomness from `crypto/rand`?
6. Is there a check-then-use gap an attacker could race? Can I use an fd-based call instead?
7. Did I use `errors.Is(err, os.ErrNotExist)` rather than the banned `os.IsNotExist`? (see `errors.md`)
