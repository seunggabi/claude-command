# Claude Commands

Custom commands for Claude Code CLI.

## Model

Switch between Claude models:

```shell
./model.sh sonnet    # Switch to the latest Sonnet
./model.sh opus      # Switch to the latest Opus
./model.sh haiku     # Switch to the latest Haiku
./model.sh show      # Show current model
```

## Prerequisites

The following tools must be installed:

| Tool                                                              | Min Version | Verify             | Install                                                         |
| ----------------------------------------------------------------- | ----------- | ------------------ | --------------------------------------------------------------- |
| [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) | -           | `claude --version` | [Official Docs](https://docs.anthropic.com/en/docs/claude-code) |
| [Git](https://git-scm.com/)                                       | 2.0+        | `git --version`    | `brew install git`                                              |
| [GitHub CLI](https://cli.github.com/)                             | 2.0+        | `gh --version`     | `brew install gh`                                               |
| [Node.js](https://nodejs.org/) (for skills)                       | 16.0+       | `node --version`   | `brew install node`                                             |

### GitHub CLI Authentication

After installing GitHub CLI, authentication is required:

```bash
gh auth login
```

Verify authentication status:

```bash
gh auth status
```

## Installation

### Global Installation (Available in all projects)

Installs commands, CLAUDE.md rules, and settings globally:

```bash
rm -rf /tmp/claude-command && \
git clone https://github.com/seunggabi/claude-command.git /tmp/claude-command \
&& /tmp/claude-command/install.sh --global && rm -rf /tmp/claude-command
```

This installs:
- Commands → `~/.claude/commands/`
- Skills → `~/.claude/skills/` (strategy, windows-optimize) + Claude Code Skills (obra/superpowers, blader/humanizer, nextlevelbuilder/ui-ux-pro-max-skill, vercel-labs/skills, seunggabi/mac-optimize)
- Settings → `~/.claude/settings.json`
- Rules → `~/.claude/CLAUDE.md`

### Project-specific Installation

Installs commands, settings, and rules to the current project only:

```bash
rm -rf /tmp/claude-command && \
git clone https://github.com/seunggabi/claude-command.git /tmp/claude-command && \
/tmp/claude-command/install.sh && rm -rf /tmp/claude-command
```

This installs:
- Commands → `.claude/commands/`
- Skills → `.claude/skills/` (strategy, windows-optimize) + Claude Code Skills (obra/superpowers, blader/humanizer, nextlevelbuilder/ui-ux-pro-max-skill, vercel-labs/skills, seunggabi/mac-optimize)
- Settings → `.claude/settings.json`
- Rules → `.claude/CLAUDE.md`

### Star Request

After a successful install, the installer may ask once whether you want to star this repository on GitHub (default: no; no answer within 30 seconds counts as no). It asks only when both input and output are a terminal, and never in CI or when run as root. Nothing is starred unless you answer `y`. Users who have already starred it are not asked, and it is never asked again on re-runs or updates (a marker is kept in `${XDG_CONFIG_HOME:-~/.config}/claude-command/star-offered`). Set `CLAUDE_COMMAND_NO_STAR=1` to turn it off. It does not run for `--uninstall`.

### Update

Re-run the install command. The installer is idempotent — it replaces the managed block and overwrites commands without affecting other content.

### Uninstall

```bash
# Remove rules block (preserves other content)
./install.sh --uninstall
```

**Note:** The installer automatically adds Claude Code skills (superpowers, humanizer, ui-ux-pro-max, vercel-labs, mac-optimize). If `npx` is not available, manual installation instructions will be displayed.

## Settings

`settings.json` is merged into yours (a backup is made first). The merge adds a few environment values, `deny` rules for `.env` files, keys and `ssh`, always-on thinking, and the session log hook. Where a key exists on both sides, this repository's value wins.

Permission prompts and the sandbox are left as you have them. To turn both off (`permissions.defaultMode: "bypassPermissions"` and `sandbox.enabled: false`), add `--bypass-permissions` to the install command. Claude Code then acts without asking, so use it only where you accept that.

Versions up to v1.12.0 set both without asking, and updating does not undo it. To go back, remove `defaultMode` under `permissions` and the `sandbox` block from `~/.claude/settings.json` (or `.claude/settings.json` for a project install).

Session logs are automatically saved to `.claude/logs/{session_id}.jsonl` via `UserPromptSubmit` hook.

## Commands

| Command           | Description                                    |
| ----------------- | ---------------------------------------------- |
| `/commit-push-pr` | Create issue → branch → commit → push → PR            |
| `/done`           | Merge PR → close issue → cleanup                      |
| `/cppdt`          | Full release cycle: PR → merge → tag (with 3x retry)  |
| `/sync`           | Rebase current branch with main                       |
| `/cleanup`        | Remove merged local/remote branches                   |
| `/status`         | Show project status (git, issues, PRs)                |
| `/tag`            | Smart version tag with auto semver bump               |
| `/release`        | Create version tag and GitHub release                 |
| `/changelog`      | Generate changelog from commits                       |
| `/strategy`       | Multi-agent repo analysis & next-step planning        |
| `/mac-optimize`   | macOS checkup and cleanup (skill)                     |
| `/windows-optimize` | Windows checkup and cleanup (skill)                 |

### `/commit-push-pr`

Analyzes changes → creates issue → creates branch → commits → pushes → creates PR.

Format: `{type}/#{issue_number}_{alias}` → `(#{issue_number}) {type}: {description}`

### `/done`

Checks CI status → merges PR (squash) → closes issue → cleans up local branch.

### `/cppdt`

Full release cycle: `/commit-push-pr` → `/done` → `/tag`.

Each phase retries up to 3 times on failure.

**Usage:** `/cppdt` | `/cppdt major` | `/cppdt v2.0.0`

### `/sync`

Rebases current branch with main (stash → fetch → rebase → restore → force push).

### `/cleanup`

Removes merged local and remote branches (with confirmation). Also handles `[gone]` branches (remote deleted, local still exists).

### `/status`

Shows git status, recent commits, open issues/PRs, and assigned items.

### `/tag`

Auto version bump from commits or explicit version.

**Usage:** `/tag` | `/tag v2.0.0` | `/tag patch|minor|major`

**Auto-detection:** `feat` → MINOR, `fix/chore` → PATCH, `BREAKING` → MAJOR

### `/release`

Creates annotated tag and GitHub release with generated changelog.

### `/changelog`

Generates markdown changelog grouped by commit type.

### `/strategy`

Multi-agent repo analysis with 7 specialized agents run in parallel (Architect, Product, Security, Ops, Performance, Quality, DX).

Outputs 12 reports to `./strategy/` including strategy, backlog, and roadmap.

Also available as an auto-triggering skill — Claude will suggest it when you ask "what should I work on?" or "analyze this repo".

### `/mac-optimize`

Installed as a skill from [seunggabi/mac-optimize](https://github.com/seunggabi/mac-optimize), which keeps its own docs and guard hook. It diagnoses the Mac, runs five read-or-clean agents in parallel, asks before anything that needs your decision, and ends with a before/after report. `/mac-optimize report` changes nothing.

### `/windows-optimize`

Installed as a skill from this repository. It checks the disk, startup programs and services on Windows, then guides disk cleanup, MySQL tuning, service management and bloatware removal.

## Conventions

### Branch Naming

```text
{type}/#{issue_number}_{alias}
```

Examples:

- `feat/#123_add-login`
- `fix/#124_fix-auth-bug`
- `refactor/#125_cleanup-code`
- `chore/#126_update-deps`

### Commit Message Format

```text
(#{issue_number}) {type}: {description}
```

Examples:

- `(#123) feat: add login feature`
- `(#124) fix: fix authentication bug`

### PR Title Format

```text
(#{issue_number}) {type}: {description}
```

## References

- [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
- [Branch Naming Convention](https://gist.github.com/seunggabi/87f8c722d35cd07deb3f649d45a31082)
