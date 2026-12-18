<div align="center">

# `└>` Bashline

**A fast, opinionated, Git-aware prompt for Bash.**
Single C source file · Statically linked `libgit2` · Hard timeout so your shell never hangs.

</div>

https://github.com/user-attachments/assets/4638616f-2acb-4ccc-8597-7b4077686466

---

## Why Bashline?

Most Git prompts feel instant on small local repos and grind to a halt on monorepos, NFS mounts, or slow filesystems.

Bashline is built to stay responsive no matter where you `cd`:

- **Hard timeout guarantee** — Git status collection runs in a forked child process over a `pipe2()` with a monotonic `poll()` deadline (default `500ms`). If a repository is too slow, Bashline sends `SIGKILL`, prints `[!!]`, and returns your prompt immediately — **while still showing the current branch**.
- **Single-file C + static `libgit2`** — All prompt logic lives in [`main.c`](main.c). No runtime dependencies, no shell subcommand storms, no background daemons.
- **Signal without noise** — Every indicator has a fixed position and color so you can read branch, conflicts, upstream drift, and command failures at a glance.

---

## Git State

Symbols appear in a fixed order with their respective counts:

| Symbol | Meaning | Example |
| :---: | --- | --- |
| `=` | Conflicted files | `=2` |
| `*` | Stashes | `*1` |
| `x` | Deleted files | `x1` |
| `»` | Renamed files | `»1` |
| `!` | Modified files | `!3` |
| `+` | Staged files | `+2` |
| `?` | Untracked files | `?4` |
| `⇡` | Commits ahead of upstream | `⇡1` |
| `⇣` | Commits behind upstream | `⇣2` |
| `⇕` | Diverged from upstream | `⇕⇡3⇣1` |

Active Git operations are detected and flagged automatically:
`MERGE` · `REBASE` · `CHERRY-PICK` · `REVERT` · `BISECT` · `AM`

---

## Quickstart

### 1. Install

**Prebuilt binary** — download `bashline` from the [latest release](../../releases/latest):

```bash
mkdir -p "$HOME/.local/bin"
install -m 755 "path/to/bashline" "$HOME/.local/bin/bashline"
```

**Build from source** — requires a C compiler, `make`, and `cmake`:

```bash
git clone --recurse-submodules https://github.com/KaravellasYiannis/bashline.git
cd bashline
make
make setup
```

`make` compiles `./bashline`. `make setup` installs it to `~/.local/bin/bashline` and appends the Bashline block to `~/.bashrc` (safe to run more than once).

### 2. Enable in `~/.bashrc`

If you installed the binary manually, add this to `~/.bashrc` and reload:

```bash
PROMPT_COMMAND='PS1="$("$HOME/.local/bin/bashline" "$?")"'
```

```bash
source ~/.bashrc
```

---

## Configuration

Bashline defaults to **500 ms** for collecting Git status, stashes, and upstream divergence. When it times out, the branch stays visible with `[!!]`:

```text
┌[dev@zeno]-(/m/n/monorepo)-[git://main[!!]]
└>
```

Override the timeout with `BASHLINE_TIMEOUT_MS` in `~/.bashrc`:

```bash
# Ultra-snappy for slow network mounts
export BASHLINE_TIMEOUT_MS=100

# Disable the timeout completely
export BASHLINE_TIMEOUT_MS=0
```

---

## License

MIT — see [LICENSE](LICENSE).
