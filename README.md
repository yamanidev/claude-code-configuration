## About

My personal [Claude Code](https://claude.com/claude-code) configuration.

## Approach

- **Manual invocation only.** Every skill explicitly opts out of auto-loading. The default Claude Code behavior is to auto-select skills whose descriptions look relevant to the conversation, and I'd rather control which mode I'm in.

- **Workflow-driven.** Each skill is a workflow for one mode of work: shipping changes, reviewing code, writing tests, writing tickets, discussing product...

- **Global hard limits.** Universal guardrails applied across all skills, found in [`CLAUDE.md`](CLAUDE.md), which Claude Code auto-loads for every session.

- **Bypass permissions by default.** [`settings.json`](settings.json) sets `permissions.defaultMode: bypassPermissions` so Claude Code runs without prompting before each tool call. Work happens in version-controlled repositories, so `git diff` shows me exactly what changed, I found that approvals were more annoying than safe, so I turn them off.

## Skills

- **[`/database`](skills/database/SKILL.md)** — database design, querying, indexing, transactions; relational by default, scope-tagged for non-relational
- **[`/devops`](skills/devops/SKILL.md)** — DevOps and infrastructure mentorship
- **[`/draft-logo`](skills/draft-logo/SKILL.md)** — drafting a logo mark for a project via an iterative HTML gallery of SVG concepts
- **[`/handoff`](skills/handoff/SKILL.md)** — handing off a session's context to the next agent. Name inspired from [Matt Pockock](https://github.com/mattpocock/skills/)
- **[`/investigate`](skills/investigate/SKILL.md)** — read-only investigation: understanding how code works, confirming behavior, diagnosing bugs
- **[`/linux`](skills/linux/SKILL.md)** — Linux internals and operations
- **[`/meta`](skills/meta/SKILL.md)** — authoring Claude Code configuration (skills, CLAUDE.md, settings, hooks, agents, plugins)
- **[`/product`](skills/product/SKILL.md)** — product and UX decisions
- **[`/review-code`](skills/review-code/SKILL.md)** — structured code/PR feedback
- **[`/ship`](skills/ship/SKILL.md)** — extending and fixing production code
- **[`/test`](skills/test/SKILL.md)** — testing against requirements
- **[`/write-bug-ticket`](skills/write-bug-ticket/SKILL.md)** — turning an observed defect into a bug ticket a developer can reproduce and weigh
- **[`/write-ticket`](skills/write-ticket/SKILL.md)** — turning a feature or change into a well-scoped development ticket

Invoke any of them by typing `/<name>` in Claude Code. They never run unless you ask.

## Skill prerequisites

A few skills need external tools on `PATH`:

- `/draft-logo` requires `rsvg-convert` (from `librsvg`) for rasterizing final SVG assets to PNG. Install via your package manager — `librsvg2-bin` on Debian/Ubuntu, `librsvg2-tools` on Fedora, `librsvg` on Arch or macOS Homebrew.

## Install

```bash
git clone git@github.com:yamanidev/claude-code-configuration.git
cd claude-code-configuration
./install.sh
```

`install.sh` symlinks four things into a Claude Code config directory:

- `skills/` → `<config>/skills`
- `CLAUDE.md` → `<config>/CLAUDE.md`
- `settings.json` → `<config>/settings.json`
- `sounds/` → `<config>/sounds`

With no arguments, it targets the default `~/.claude`. Pass one or more paths to target a different config dir(s):

```bash
./install.sh ~/.claude-work ~/.claude-personal
```

That's the form to use if you run multiple Claude Code accounts side-by-side via `CLAUDE_CONFIG_DIR`, the setup I describe in [How to Use Multiple Claude Code Accounts (Work & Personal)](https://mohamedyamani.com/blog/multiple-claude-code-accounts-work-personal/).

When a session ends, Claude Code prints `claude --resume <session-id>`, which points at the default account. To have it print the alias you typed instead, set `CLAUDE_CODE_RESUME_HINT_COMMAND` to the alias name inside the alias itself:

```bash
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work CLAUDE_CODE_RESUME_HINT_COMMAND=claude-work claude'
```

When given more than one config dir, `install.sh` ends by printing this launch command for each of them, written for your shell. It reads `$SHELL` to pick bash, zsh or fish, and assumes PowerShell on Windows, where it prints an equivalent function. It never edits your startup script, so paste the lines in yourself.

To stay up-to-date with this configuration, just run `git pull`, updates propagate through the symlinks automatically. The status line variant is the one exception, see below.

Run `./install.sh --help` for usage details.

### Windows

The setup runs on native Windows through [Git for Windows](https://git-scm.com/download/win), which Claude Code also uses to run hooks and the status line.

- Run `install.sh` from Git Bash, not PowerShell.
- Run it the first time from a Git Bash opened with "Run as administrator". Windows only lets an administrator create symlinks. The links keep working afterwards, so later runs need no elevation.
- Keep the clone outside the Temp folder. Claude Code does not load a `CLAUDE.md` symlink whose target lives there.
- For the status line, install `jq` with `winget install jqlang.jq`.

The needs-input sound plays through `powershell.exe`, since `paplay` and `afplay` do not exist on Windows.

## Status line

The script also offers a statusline customization, requires `jq`. Off by default, pass `--statusline` to `install.sh` to enable it.
- Line 1: Directory Claude Code was launched from, with the configuration directory name appended for multi-account setups
- Line 2: Active model and version, with its context window size
- Line 3: Usage for both the 5 hour and 7 days windows (color-coded by threshold), and current-session context as an absolute token count (green < 80k, yellow 80–160k, red ≥ 160k) as a heuristic tracking for quality degradation, independent of whether the model advertises a 200k or 1M window

![Status line example showing the three metrics color-coded independently](assets/statusline.svg)

With `--statusline`, `install.sh` first generates `settings-with-statusline.json` from `settings.json` plus [`statusline.json`](statusline.json), which holds only the `statusLine` block. It then links that generated file, not `settings.json`, into the config dir: `settings-with-statusline.json` → `<config>/settings.json`. The generated file is git-ignored, so after a `git pull` that touches either source, re-run `./install.sh --statusline` or `scripts/build_settings.sh` to refresh it. Edit the two sources, never the generated file.

## License

[MIT](LICENSE)
