![YOLO - AI CLI Wrapper with Worktree Isolation](hero-banner.jpg)

# YOLO - AI CLI Tool Wrapper with Worktree Support

[![69% Vibe_Coded](https://img.shields.io/badge/69%25-Vibe_Coded-ff69b4?style=for-the-badge&logo=claude&logoColor=white)](https://github.com/ai-ecoverse/vibe-coded-badge-action)

> "You Only Launch Once... but in an isolated git worktree!"

YOLO launches AI coding assistants with their "skip the permission prompts" flags already set, and can drop each session into its own git worktree so the agent never touches your main checkout.

## Why YOLO?

Every agent CLI spells "stop asking me" differently: `--dangerously-skip-permissions`, `--allow-all-tools`, `--yes-always`, `--yolo`. YOLO remembers them for you. Because running an agent without prompts is exactly when you want a safety net, `yolo -w` gives each session a throwaway branch and worktree in `.yolo/`, and `yolo --mop` sweeps them all away when you're done.

> **What you're agreeing to:** YOLO adds the flags that let an agent run commands and edit files without asking. It doesn't sandbox anything itself. A worktree keeps changes off your current branch, but the agent still has your user's full access to the machine. Use `--dry-run` to see the exact command before it runs.

## Installation

```bash
curl -fsSL https://raw.githubusercontent.com/ai-ecoverse/yolo/main/install.sh | sh
```

Or from a clone:

```bash
git clone https://github.com/ai-ecoverse/yolo.git
cd yolo
./install.sh
```

The installer copies `executable_yolo` to `~/.local/bin/yolo`, makes it executable, and adds `~/.local/bin` to your `PATH` if needed. Restart your shell (or `source` your shell config) afterwards. YOLO is a bash script; it works from bash, zsh, fish, elvish and other shells as long as `bash` and `git` are installed.

To uninstall, delete `~/.local/bin/yolo`.

## Usage

```bash
yolo claude                          # claude --dangerously-skip-permissions
yolo codex "implement feature X"     # codex --dangerously-bypass-approvals-and-sandbox "implement feature X"
yolo -w claude "big refactor"        # same, but in a fresh worktree at .yolo/claude-1
yolo -n claude "test changes"        # dry run: print the command, don't run it
yolo --mop                           # clean up every .yolo/ worktree and branch
```

Run `yolo --help` for the full list of options.

### Full YOLO Mode

Run `yolo` with no command and it picks one of the supported agents installed on your `PATH` at random. Even choosing your AI assistant is too much commitment. `yolo -w` does the same inside a new worktree, and `yolo --dry-run` tells you which agent it would have picked.

### Editor Mode

`yolo -e <agent>` opens `$EDITOR` (default `vi`) so you can write a longer prompt. When you save and quit, the text becomes the prompt. Lines starting with `#` are dropped. It works with a single agent, with multi-agent mode (every agent gets the same prompt) and with full YOLO mode, and it combines with `-w`.

### Multi-Agent Mode

Give a comma-separated list of agents to run them side by side on the same task:

```bash
yolo codex,claude,gemini "build a devcontainer and run tests"
yolo -a "say your name"              # every supported agent found on this machine
```

Each agent gets its own split pane and its own worktree at `.yolo/<agent>-N`. Up to 12 agents are supported. Multi-agent mode needs the [Ghostty](https://ghostty.org) terminal with AppleScript support (macOS), and it closes the splits when the agents exit.

### Worktree Mode

`-w` (or `--worktree`) creates a branch named `<agent>-N`, using the lowest free number, checks it out at `.yolo/<agent>-N`, and starts the agent there. Your original checkout stays untouched, so you can run several sessions at once and merge or discard each branch on its own.

```
your-repo/
├── .yolo/
│   ├── claude-1/
│   ├── claude-2/
│   └── codex-1/
└── (your main code)
```

When the agent exits, YOLO asks whether to remove the worktree and branch. Add `-c` / `--clean` to remove them without asking, or `-nc` / `--no-clean` to keep them. Add `/.yolo/` to your `.gitignore` so the directory never gets committed. You must be inside a git repository.

#### Native Worktree Delegation

Some agents manage their own worktrees. For a single-agent run, `yolo -w` hands off to their native flag instead of creating a `.yolo/` worktree, and `-c` / `-nc` don't apply:

| Agent | Native flag | When |
|-------|-------------|------|
| `claude` | `--worktree` (in `.claude/worktrees/`) | always |
| `grok`, `droid` | `-w` / `--worktree` | always |
| `gemini` | `--worktree` | only if `experimental.worktrees` is enabled in gemini's settings |
| `qwen` | `--worktree` (in `.qwen/worktrees/`) | on versions that have the flag |

If the installed `gemini` or `qwen` doesn't support it, YOLO falls back to a normal `.yolo/` worktree. Multi-agent mode always uses `.yolo/` worktrees.

#### Dependency Auto-install

A fresh worktree has no `node_modules/`, so an agent's local lint and test runs can pass or fail for the wrong reasons while CI, which does a clean install, disagrees. To avoid that, `-w` runs the CI-style install in the background, picked from the lockfile:

| Lockfile | Command |
|----------|---------|
| `package-lock.json` / `npm-shrinkwrap.json` | `npm ci` |
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `yarn.lock` | `yarn install --immutable` (`--frozen-lockfile` on Yarn 1.x) |
| `bun.lockb` / `bun.lock` | `bun install --frozen-lockfile` |
| `uv.lock` | `uv sync --frozen` (into `.venv`; use `uv run` or activate it) |

The agent starts right away while the install runs. It also covers natively delegated worktrees once they appear. Status and logs go under the worktree's git dir (`<gitdir>/yolo-deps/`), so `git status` stays clean. Nothing is reinstalled if the lockfile hasn't changed, and an install you made yourself is reused rather than wiped. A bare `requirements.txt` is never installed.

Skip it for one run with `-wn` or `--no-install`, or everywhere with `export YOLO_INSTALL_DEPS=false`.

### Cleanup Mode

`yolo --mop` (or `-m`) tidies the current repository. It finds processes running inside `.yolo/` and asks before killing them, then removes every `.yolo/` worktree, deletes the agent branches (`claude-N`, `codex-N`, …) and removes the empty `.yolo/` directory. Use it after interrupted sessions or whenever you want a fresh start. It has no dry-run, and it force-deletes the agent branches even when they aren't merged. Push or merge any work you want to keep first.

To find forgotten `.yolo/` worktrees across **every** repository on your machine, use [gh-reaper](https://github.com/ai-ecoverse/gh-reaper#readme). It sorts them by age and size and skips any with uncommitted or unpushed work.

### Supported Commands

| Command | Flags added |
|---------|-------------|
| [`codex`](https://github.com/openai/codex) | `--dangerously-bypass-approvals-and-sandbox` |
| [`claude`](https://github.com/anthropics/claude-code) | `--dangerously-skip-permissions` |
| [`copilot`](https://github.com/github/copilot-cli) | `--allow-all-tools --allow-all-paths` |
| [`droid`](https://docs.factory.ai) | *(none; prompt passed positionally)* |
| [`amp`](https://ampcode.com) | `--dangerously-allow-all` |
| [`aider`](https://github.com/paul-gauthier/aider) | `--yes-always` (prompts need Ghostty, which types them in) |
| [`cursor-agent`](https://cursor.com/cli) | `--force` |
| [`gemini`](https://github.com/google-gemini/gemini-cli) | `--yolo` (+ `-i` with a prompt) |
| [`qwen`](https://github.com/QwenLM/qwen-code) | `--yolo` (+ `-i` with a prompt) |
| [`opencode`](https://github.com/sst/opencode) | *(none)* |
| [`kimi`](https://kimi.moonshot.cn) | `--yolo` (prompts need Ghostty, which types them in) |
| [`crush`](https://charm.sh/crush) | `--yolo` (prompts need Ghostty, which types them in) |
| [`goose`](https://github.com/block/goose) | *(none; prompt passed on stdin)* |
| [`auggie`](https://www.augmentcode.com) | `--allow-indexing` (+ `--print` with a prompt) |
| `grok` | `--yolo` (Grok Build by xAI) |
| [`pi`](https://github.com/earendil-works/pi) | *(none; pi already auto-approves every tool call)* |
| *(other)* | `--yolo` |

## Configuration

```bash
export YOLO_FLAGS_claude="--custom-flag"     # replace claude's flags
export YOLO_FLAGS_cursor_agent="--force"     # hyphens become underscores
export YOLO_INSTALL_DEPS=false               # never auto-install dependencies
export YOLO_DEBUG=true                       # print debug output
```

`YOLO_FLAGS_<command>` replaces the flags YOLO would add, and works for commands not in the table too.

### Dry-Run Mode

`yolo --dry-run` (or `-n`) prints the exact command YOLO would run, then stops. It works with single-agent, multi-agent, full YOLO and `-w` runs. It does **not** preview `--mop`: `yolo -n --mop` still cleans up for real.

### Kimi CLI Detection

When YOLO runs inside Kimi CLI, it notices from the process tree and prints `Detected Kimi CLI environment!`. No setup is needed.

## Troubleshooting

- **`yolo: command not found`:** `~/.local/bin` isn't on your `PATH`. Add `export PATH="$HOME/.local/bin:$PATH"` to your shell config (`set -Ux PATH $HOME/.local/bin $PATH` in fish), then restart the shell.
- **Worktree creation fails:** run it from inside a git repository that has at least one commit.
- **Flags clash:** if you pass a flag that conflicts with the one YOLO adds, override it with `YOLO_FLAGS_<command>` or call the tool directly.

## Development

All of YOLO is one script, [`executable_yolo`](executable_yolo). [`install.sh`](install.sh) installs it and [`test.sh`](test.sh) tests it. Before opening a pull request, run both checks that CI runs:

```bash
./test.sh
shellcheck executable_yolo install.sh test.sh
```

## Related Projects

YOLO is part of the **[AI Ecoverse](https://github.com/ai-ecoverse/.github)**, a set of tools for AI-assisted development:

- [gh-reaper](https://github.com/ai-ecoverse/gh-reaper#readme) - Finds and removes stale git worktrees, including the `.yolo/` ones, across all your repos
- [ai-aligned-git](https://github.com/ai-ecoverse/ai-aligned-git#readme) - Git wrapper that keeps AI agents to safe commit practices
- [ai-aligned-gh](https://github.com/ai-ecoverse/ai-aligned-gh#readme) - GitHub CLI wrapper that attributes AI actions properly
- [as-a-bot](https://github.com/ai-ecoverse/as-a-bot#readme) - GitHub App token broker for bot attribution
- [upskill](https://github.com/ai-ecoverse/gh-upskill#readme) - Installs Claude/agent skills from other repositories
- [vibe-coded-badge-action](https://github.com/ai-ecoverse/vibe-coded-badge-action#readme) - Badge showing how much of a repo is AI-generated
- [gh-workflow-peek](https://github.com/ai-ecoverse/gh-workflow-peek#readme) - Smarter GitHub Actions log filtering

## License

Apache License 2.0

Copyright 2025 Lars Trieloff
