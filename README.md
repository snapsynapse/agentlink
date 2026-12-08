# Agentlink

[![Checks](https://github.com/snapsynapse/agentlink/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/snapsynapse/agentlink/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Project Status: Unsupported – The project has reached a stable, usable state but the author(s) have ceased all work on it. A new maintainer may be desired.](https://www.repostatus.org/badges/latest/unsupported.svg)](https://www.repostatus.org/#unsupported)

> **Status: [Unsupported](https://www.repostatus.org/#unsupported).** Agentlink stopped development on November 21, 2026. v1.0.0, released December 8, 2026, is the final release: the v0.7.0 code, declared stable under Semantic Versioning, with no functional changes. Existing symlinks keep working without it. Automatic triggers installed by earlier releases keep running until you remove them; see [Uninstall](#uninstall). Releases up to v0.6.0 have a high-severity vulnerability, [GHSA-jjf5-5jgx-hg9g](https://github.com/snapsynapse/agentlink/security/advisories/GHSA-jjf5-5jgx-hg9g); upgrade to v1.0.0 or uninstall. The project record is at https://agentlink.run/.

[![Agentlink, for the record (2026): play the record video on agentlink.run](https://agentlink.run/imgs/legacy-poster.jpg)](https://agentlink.run/#record-video)

*Agentlink, for the record (2026). [Watch the record video](https://agentlink.run/#record-video) or read the [transcript](https://agentlink.run/#transcript).*

> **Origin.** Agentlink began as [martinmose/agentlink](https://github.com/martinmose/agentlink) by Martin Mose Facondini (MIT). This repository is the Snap Synapse-maintained standalone continuation, extended with `detect`, `scan`, `hooks` (trigger installation retired in v0.7.0), automatic backup, global-config support, and integration tests. See [NOTICE](NOTICE) for full attribution and lineage.

Sync one AGENTS.md to every AI coding tool on your machine, with **zero magic**, just symlinks.

Different tools want different files at project root: `AGENTS.md` (OpenAI/Codex, OpenCode), `CLAUDE.md` (Claude Code), `GEMINI.md`, etc. There's no standard, and I'm not waiting for one. **Agentlink** solves the basic need: keep your **personal** instruction files (in `~`) and your **project** instruction files in sync **without generators**. Edit one, they all reflect it.

Creating instruction files is easy with `/init` commands, but keeping them up to date is the hard part -- and expensive too. Good instruction files are often crucial and make a huge difference when using agentic tools. Since they're so important, these files are typically generated with expensive models. Why pay repeatedly to regenerate similar content across different tools?

**Future-proof by design:** We don't know what tomorrow brings in the AI tooling space, but agentlink is ready. New tool expects `.newtool/ai-config.md`? Just add it to your config. Complex nested structure like `workspace/ai/tools/newframework/instructions.md`? No problem. Agentlink automatically creates the directories and symlinks without any code changes needed.

> Scope: **instruction files only**. No MCP `.mcp.json` or chain configs. Simple on purpose.

## GuideCheck

Agentlink publishes a GuideCheck Human-Verifiable Assistant Guide for bounded local review, build, and test work:

- Assistant guide: https://agentlink.run/.well-known/assistant-guide.txt
- Manifest: https://agentlink.run/.well-known/assistant-guide-manifest.txt
- AI posture: https://agentlink.run/.well-known/aiposture
- Target conformance: GuideCheck Level 4, the highest guide-file level. Level 5 requires a conformant assistant runtime and is not claimed by this repository.

The guide and manifest are tracked twice: review copies at repository root and byte-identical served copies under `docs/.well-known/`. CI rejects drift. The guide is anchored to the v1.0.0 release (guide 1.2.5, unchanged; its install actions fetch v0.7.0, the same code), and a DNS TXT record at `_assistant-guide.agentlink.run` carries the same SHA-256 as an independent channel; independent verification is required. Matching local copies alone do not establish Level 4.
Before asking an assistant to perform local Agentlink setup or verification work, verify the guide, read it in full, and approve proceeding under the reported level.

The AI posture is likewise tracked as byte-identical root and served copies. It
states the local-only data and execution boundaries of the CLI; it is not an
API or a claim about the behavior of tools Agentlink configures.

## Website guides

- [How to sync AGENTS.md with symlinks](https://agentlink.run/guides/agents-md-symlinks/)
- [CLAUDE.md and AGENTS.md: symlink or wrapper?](https://agentlink.run/guides/claude-md-and-agents-md/)
- [AI instruction files in monorepos](https://agentlink.run/guides/monorepo-instruction-files/)
- [Supported tools and instruction-file paths](https://agentlink.run/reference/supported-tools/)

---

## Why Agentlink?

- **One real file, many aliases**: pick a *source* (`CLAUDE.md` or `AGENTS.md` or whatever), symlink the rest.
- **Layering stays explicit**: keep a tool-specific file real when it imports the shared source and adds tool-only guidance; omit that file from Agentlink's links.
- **No codegen**: no templates, no transforms, no surprise diffs.
- **Project + global**: works in repos *and* under `~/.config/...`.
- **Auto-detect**: scans your system for installed AI tools and reports what it finds.
- **Repo scanning**: walks a directory tree and wires up symlinks in every git repo that has an AGENTS.md.
- **Automatic triggers** (retired in v0.7.0): earlier releases could install git hooks, a shell hook, and a LaunchAgent to sync without manual runs.
- **Idempotent**: re-run safely; replacing broken or misdirected links requires `--force`.
- **Portable**: works on macOS and Linux.
- **Future-ready**: handles any directory structure, automatically creates paths. Tomorrow's AI tool? Just add its path.

---

## How it works

You tell Agentlink which file is the **source**, and which other files should **link** to it. Agentlink creates/fixes symlinks accordingly.

```yaml
# .agentlink.yaml (in project root)
source: AGENTS.md
links:
  - CLAUDE.md                             # Claude Code
  - .github/copilot-instructions.md       # GitHub Copilot
  - .cursorrules                           # Cursor AI
  - GEMINI.md                              # Gemini CLI
```

Result:
```
./AGENTS.md                              # real file you edit
./CLAUDE.md                           -> AGENTS.md  (symlink)
./.github/copilot-instructions.md     -> ../AGENTS.md  (symlink)
./.cursorrules                        -> AGENTS.md  (symlink)
./GEMINI.md                           -> AGENTS.md  (symlink)
```

### Identical aliases vs. layered wrappers

Use a symlink when two tools should read identical bytes. Use a real tool-specific wrapper when one tool needs the shared instructions plus its own additions. For Claude Code, keep `CLAUDE.md` out of `links` and commit it as a real file:

```markdown
@AGENTS.md

## Claude-specific guidance

Use plan mode for changes under `src/billing/`.
```

Agentlink continues to manage the aliases that remain in `.agentlink.yaml`. It does not generate, parse, or rewrite the wrapper. Claude Code expands the import and then appends the remaining `CLAUDE.md` content; Claude's own hierarchy determines how root, parent, local, and nested files combine. Agentlink does not normalize precedence between harnesses. See the [Claude Code memory documentation](https://code.claude.com/docs/en/memory).

For monorepos, the practical rule is "symlink by default, real wrapper at exception points": place a sibling alias beside each nested `AGENTS.md` when the tool documents nested discovery, but replace an alias with a real importing wrapper wherever that tool needs additional local guidance. Limited Edition Jonathan's [AGENTS.md guide for the CEO of Shopify](https://limitededitionjonathan.substack.com/p/i-wrote-this-agentsmd-guide-for-the) describes the nested symlink workaround and the operational problem it addresses. Agentlink can create the identical aliases with `scan --nested`; wrapper contents remain a manual, committed project decision.

Gemini CLI can similarly be configured to load `AGENTS.md` directly through `context.fileName`, avoiding a `GEMINI.md` alias. See the [Gemini CLI context documentation](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md).

Global mode (in HOME) is the same idea:

```yaml
# ~/.config/agentlink/config.yaml
source: ~/AGENTS.md
links:
  - ~/.claude/CLAUDE.md
  - ~/.codex/AGENTS.md
  - ~/.gemini/GEMINI.md
  - ~/.config/AGENTS.md
  - ~/.factory/AGENTS.md
  - ~/.config/opencode/AGENTS.md
```

Project configs are scoped to their repository. A `.agentlink.yaml` arrives with whatever you clone, and the git and zsh hooks from earlier releases applied it automatically, so its `source` and every link must resolve inside the directory that holds the config, after symlinks are followed. `~/`, absolute, and `..` paths are accepted only when they stay inside it, and a directory symlink inside the repository can't carry a link or source out of it. `scan` applies the same rule to every repository it visits. Links into your home directory belong in the global config, which you own.

---

## Install

### Homebrew (macOS and Linux)

```bash
brew install snapsynapse/tap/agentlink
```

The formula lives in [snapsynapse/homebrew-tap](https://github.com/snapsynapse/homebrew-tap) and installs the same checksummed binaries as the release page.

### Pre-built binary

Download the binary for your platform from the [latest release](https://github.com/snapsynapse/agentlink/releases/latest), verify it against `SHA256SUMS.txt`, then:

```bash
chmod +x agentlink-darwin-arm64 && mv agentlink-darwin-arm64 /usr/local/bin/agentlink
```

Binaries: `darwin-arm64`, `darwin-amd64`, `linux-amd64`, `linux-arm64`. The v1.0.0 SHA-256 values, published here separately from the release:

```text
e7878ee3ca37b49f29be4a3fa7896e391a1ad01bc6549a83d194d28def4f99aa  agentlink-darwin-arm64
7617a8d6312811c07720ef7dcc49afe0f2a6b5802730c7051244d6f3044b3093  agentlink-darwin-amd64
d80dbef82f3e65417f137c72cc505f259cbe350a9cd68f7e83be17c219d0a003  agentlink-linux-amd64
16ed2065f8aab39e49e8f905511432f6fb59b84567db2f283adcb117262f7cbb  agentlink-linux-arm64
```

### From source (requires Go 1.23+)

```bash
go install github.com/snapsynapse/agentlink/cmd/agentlink@latest
```

Source builds require Go 1.23 or newer. CI verifies the minimum contract with
Go 1.23.12 and current Go 1.26.8 and 1.27.1 releases, including Go 1.27.1 on
macOS.

This puts the binary in your Go bin directory (usually `~/go/bin/`). Make sure it's in your PATH:

```bash
# Check if it worked
which agentlink

# If "command not found", add Go's bin to your PATH.
# Add this line to your ~/.zshrc or ~/.bashrc:
export PATH="$HOME/go/bin:$PATH"
```

Final release: **v1.0.0**. No further distribution channels are planned.

---

## Quick Start: Global Setup

If you maintain one set of AI instructions for all your tools, this is the fastest path.

**1. Create your source file** (skip if you already have one):

```bash
# ~/AGENTS.md is the recommended global location.
# Put your instructions, conventions, and preferences here.
vim ~/AGENTS.md
```

**2. Detect your installed tools:**

```bash
agentlink detect -v
```

This shows which tools are installed and their expected config paths.

**3. Create the global config:**

```bash
mkdir -p ~/.config/agentlink
cat > ~/.config/agentlink/config.yaml << 'EOF'
source: ~/AGENTS.md
links:
  - ~/.claude/CLAUDE.md
  - ~/.codex/AGENTS.md
  - ~/.gemini/GEMINI.md
  # Add paths from 'agentlink detect' for tools you use
EOF
```

**4. Sync:**

```bash
agentlink sync
```

If any target path already has a real file, agentlink will refuse to overwrite it and tell you the file size and modification date. Your options:

```bash
cat ~/.codex/AGENTS.md         # inspect the existing file
agentlink sync --backup        # back up existing regular files to .bak, then replace
agentlink sync --force         # replace without backup (destructive)
agentlink sync --dry-run       # preview only, with no filesystem changes
```

**5. Automatic triggers** (retired):

Installing automatic triggers is no longer supported; `agentlink hooks install` exits with an error that explains how to remove them. If an earlier release installed them, remove them:

```bash
agentlink hooks remove --all
```

**6. Scan your repos** (optional):

```bash
agentlink scan ~/Git
```

Finds git repos with AGENTS.md and creates tool-specific symlinks (CLAUDE.md, GEMINI.md, etc.) in each, including git worktrees and submodule-style checkouts where `.git` is a file rather than a directory.

---

## Quick Start: Per-Project Setup

```bash
# Initialize in your project
agentlink init

# Edit the created .agentlink.yaml to match your needs
# Create your source file (e.g., AGENTS.md)

# Sync to create symlinks
agentlink sync
```

### Commands

```bash
agentlink init               # create .agentlink.yaml in current directory
agentlink sync               # create/fix symlinks based on config
agentlink check              # print status and problems
agentlink clean              # remove managed symlinks (non-destructive)
agentlink doctor             # environment + permissions sanity checks for project and global config
agentlink detect             # auto-detect installed AI coding tools
agentlink scan [dir]         # scan git repos and manage symlinks
agentlink hooks remove --all  # remove triggers installed by earlier releases
agentlink hooks status       # show installed trigger status
```

### Helpful flags

```bash
agentlink sync --dry-run     # show what would change without filesystem changes
agentlink sync --backup      # back up existing regular files to .bak before replacing
agentlink sync --force       # replace conflicting files or symlinks without backup (or -f)
agentlink sync --quiet       # suppress non-error output (or -q)
agentlink --verbose          # detailed output for any command (or -v)
```

### Handling existing files

When a target path already contains a real file (not a symlink), agentlink stops and reports the conflict with the file size and last-modified date. It never silently overwrites your files. Options:

- `--backup` backs up the existing file to `<name>.bak` (or `<name>.<timestamp>.bak`, with a numeric suffix for further collisions), then creates the symlink. Backups use an exclusive hard link so an existing backup is never overwritten. On filesystems without hard-link support, sync stops and leaves the original unchanged.
- `--force` replaces a regular file or conflicting symlink without backup. Use when you've already inspected or don't care about the existing content.
- `--dry-run` is a hard preview mode. It does not create symlinks, remove files, fix broken links, or write backups, even when combined with `--backup` or `--force`.
- Neither flag: agentlink reports the conflict and skips the file.

Agentlink refuses to recursively replace directories or special files. If a configured link path is a directory, move or rename it yourself before running `sync`.

---

## Tool Detection

Agentlink maintains a registry of known AI coding tools and their configuration paths. Run `detect` to see what's installed:

```bash
agentlink detect             # list installed tools
agentlink detect --generate  # generate .agentlink.yaml from detected tools
agentlink detect --generate --prefer-native # recommend imports/config before symlinks
agentlink detect -v          # show global config paths and AGENTS.md support
```

### Supported tools

The [homepage support listing](https://agentlink.run/#supported-tools) is the complete registry reference, including operating systems, project and global paths, integration modes, vendor sources, and caveats. It is generated from `internal/registry/tools.go`; run `go run ./cmd/update-docs` after changing the registry.

Version 0.7.0 confines project configs to their repository, retires `hooks install`, and makes `hooks remove` fully undo earlier installs. The registry is unchanged from 0.6.0. Version 1.0.0, the final release, declares that interface stable with no functional changes.

Native readers need no alias. `detect --generate --prefer-native` reports configuration or import steps instead of writing vendor settings. Detection alone does not prove instruction loading.

Existing configurations remain authoritative. After upgrading tools, review old aliases: current Qwen and Goose can read AGENTS.md directly, so a second loaded alias can duplicate instructions. Remove any Continue `config.yaml` path from Agentlink’s `links` list; keep that settings file real and use `.continue/rules/AGENTS.md` for a Markdown alias. Registry updates do not migrate existing configuration files.

## Repo Scanning

Scan a directory tree to find git repos and wire up symlinks:

```bash
agentlink scan                    # scan ~/Git (default)
agentlink scan ~/Projects         # scan a different directory
agentlink scan --dir ~/Work       # alternative syntax
agentlink scan --dry-run          # preview without changes
agentlink scan --nested           # also link beside nested AGENTS.md files
```

The scanner recognizes standard repos, git worktrees, and submodule-style checkouts where `.git` is a file. When a repository has `.agentlink.yaml`, that explicit configuration is authoritative: only its declared source and links are managed. Without a config, `scan` uses root `AGENTS.md` and the registry's root-level aliases. Existing real alias files are preserved as intentionally unmanaged unless `--force` is supplied, so a layered `CLAUDE.md` is not treated as an error.

`--nested` is opt-in and applies only to unconfigured repositories. It finds nested `AGENTS.md` files and creates sibling aliases only for registry entries with documented nested discovery, currently Claude Code and Gemini CLI. Unknown tools fail closed at the repository root rather than being assumed equivalent. The walk skips hidden directories, nested repositories, `node_modules`, `vendor`, `dist`, `build`, `handoffs`, and `working`. Tool-specific precedence is unchanged and remains the consuming harness's responsibility. The [AGENTS.md convention](https://agents.md/) gives the nearest file precedence; other tools may concatenate or order nested files differently.

The integration suite verifies the exact root and nested topology, relative targets, explicit-config authority, wrapper preservation, root-only behavior for unknown integrations, repeat-run idempotence, and byte-preserving dry runs. Registry invariants require a public documentation reference before nested discovery can be enabled, and a documentation contract keeps the generated homepage support listing aligned with the registry.

The default scan directory is `~/Git`. Override it per-invocation with the `--dir` flag or positional argument. To change the compiled default, build with:

```bash
go build -ldflags "-X github.com/snapsynapse/agentlink/internal/cli.DefaultScanDir=/your/path" ./cmd/agentlink/
```

---

## Automatic Triggers

Installing automatic triggers is retired. Earlier releases could install three, and they keep running until removed:

- **Git hooks**: `post-checkout` and `post-merge` in the global `core.hooksPath` (default `~/.config/git/hooks`), running `agentlink sync` after every clone, checkout, and pull. While a global `core.hooksPath` is set, Git ignores every repository's own `.git/hooks`.
- **Zsh hook**: a `chpwd` function in `~/.zshrc` that ran `agentlink sync` in the background on every `cd` into a configured repository.
- **LaunchAgent** (macOS): `~/Library/LaunchAgents/com.agentlink.sync.plist`, running `agentlink sync` hourly and at login, logging to `/tmp/agentlink-sync.log`.

```bash
agentlink hooks status             # check what's installed
agentlink hooks remove --all       # remove all of them
agentlink hooks remove --dry-run --all   # preview first
```

Removal deletes only the marked agentlink sections (`# >>> agentlink >>>` / `# <<< agentlink <<<`), rewriting each file atomically and keeping its permissions. Hook files that held nothing but agentlink's block are deleted. If `core.hooksPath` is agentlink's default directory and nothing else is left in it, the directory is removed and `core.hooksPath` is unset, so repository hooks run again. Otherwise removal leaves `core.hooksPath` alone and says so. The LaunchAgent's legacy logs in `/tmp` are deleted when they are regular files you own.

## Uninstall

1. Remove automatic triggers first, so nothing recreates links afterwards:

   ```bash
   agentlink hooks remove --all
   ```

2. Check for stray links. Releases up to v0.6.0 applied a cloned repository's `.agentlink.yaml` without confining it to that repository, so a hostile config could create links elsewhere in your home directory. This lists links under your home directory, three levels deep, whose target is an instruction file; your configured global links will appear too:

   ```bash
   find "$HOME" -maxdepth 3 -type l \( -lname '*AGENTS.md' -o -lname '*CLAUDE.md' \) -exec ls -l {} + 2>/dev/null
   ```

3. Optionally remove managed links. They're plain symlinks and keep working without agentlink, so this is only for links you no longer want. `clean` removes only symlinks that point at the configured source:

   ```bash
   agentlink clean            # in each configured project
   agentlink clean --global   # links from ~/.config/agentlink/config.yaml
   ```

4. Remove the binary and its config:

   ```bash
   brew uninstall agentlink   # or delete the binary you installed
   rm -r ~/.config/agentlink
   ```

---

## Config

### Project config (recommended)

See [`examples/project.agentlink.yaml`](examples/project.agentlink.yaml) for a
copyable project configuration.

Place a single file at repo root:

`.agentlink.yaml`
```yaml
source: AGENTS.md
links:
  - CLAUDE.md
  - GEMINI.md
```

Notes:
- **`source` must be a real file**, not a symlink. By default `agentlink sync` refuses a symlinked source, exits with an error, and changes nothing. `--force` links to it anyway, creating a chain that `agentlink check` still reports as a problem; point `source` at the real file instead.
- Paths in `links` are relative to the project root.
- To layer tool-specific guidance, omit that tool's path from `links` and keep its wrapper as a real committed file.

### Global config

See [`examples/global.agentlink.yaml`](examples/global.agentlink.yaml) for a
copyable global configuration.

`~/.config/agentlink/config.yaml`
```yaml
source: ~/AGENTS.md
links:
  - ~/.claude/CLAUDE.md
  - ~/.codex/AGENTS.md
  - ~/.gemini/GEMINI.md
```

### Doctor behavior

`agentlink doctor` checks project and global configuration separately. In particular, the "Global Configuration" section always inspects `~/.config/agentlink/config.yaml` directly, even when `.agentlink.yaml` exists in the current repo.

---

## Platform notes

- **macOS + Linux**: standard POSIX symlinks (`ln -s`), same behavior on both.
- **Git**: symlinks are stored as links (not file copies). That's fine; teams who dislike that can add them to `.gitignore`.

### Gitignore patterns

Since agentlink creates multiple instruction files but only one is the real source, you can gitignore all AI instruction files except your chosen source:

```gitignore
# Ignore all AI instruction files
AGENTS.md
CLAUDE.md
GEMINI.md
OPENCODE.md
.cursorrules
.github/copilot-instructions.md

# But track your chosen source file (example: tracking AGENTS.md)
!AGENTS.md
```

This keeps your repository clean while ensuring your source file is version controlled.

- **Editors/IDEs**: most follow symlinks transparently.

---

## Prior Art

Agentlink is not the first tool to tackle this problem. The ecosystem is young and fragmented; many people have built solutions independently. Here's what exists as of April 2026:

| Tool | Language | Approach | Scope |
|------|----------|----------|-------|
| [agentsync](https://github.com/dallay/agentsync) | Rust | Symlinks + MCP config generation | Per-project .agents/ directory |
| [agents](https://github.com/amtiYo/agents) | TypeScript | Config-file generation + watch mode | MCP servers + skills + instructions |
| [AI Rules Sync](https://github.com/lbb00/ai-rules-sync) | Node | Git-repo-sourced rules + adapters | Multi-repo rule federation |
| [Rulesync](https://github.com/dyoshikawa/rulesync) | Node | Bidirectional format conversion | Rules + commands + MCP + skills |
| [Vibe Rules](https://github.com/sky1core/viberules) | Node | Hard links/symlinks + VS Code ext | 15+ tools, skill management |
| [agent-sync](https://github.com/ZacheryGlass/agent-sync) | Python | Format conversion, hub-and-spoke | Claude + Copilot + Gemini |
| [agent-sync](https://github.com/GowayLee/agent-sync) | OCaml | Symlinks, AGENT_GUIDE.md canonical | Early stage |
| [claude-agents-sync](https://github.com/alexandrbasis/claude-agents-sync) | Python | PostToolUse hook, bidirectional | Claude Code only |
| [AgentLoom](https://github.com/Alpha-Coders/agent-loom) | Rust/Svelte | Desktop GUI for skill symlinks | Skills only (12+ tools) |
| [DevKit](https://github.com/ngxtm/devkit) | Node | Skill marketplace + auto-detect | Skill discovery + install |
| [AGR](https://pypi.org/project/agr/) | Python | Package manager for agent resources | Team skill distribution |

Agentlink differentiates by staying minimal (symlinks only, no codegen), supporting both global and project-level configs, and adding automation (detect and scan; automatic triggers until v0.7.0) without requiring Node/Python runtimes. The compiled Go binary has zero runtime dependencies.

For the emerging AGENTS.md standard, see [agents.md](https://agents.md/) (now under the Agentic AI Foundation / Linux Foundation).

---

## FAQ

**Why not templates or generators?**
Because most aliases should be identical. When one tool needs an additional layer, keep its wrapper real, import the shared source using that tool's supported syntax, and omit the wrapper from Agentlink's links. Agentlink deliberately does not generate or transform it.

**Do imports and nested files have the same priority everywhere?**
No cross-tool guarantee exists. Agentlink manages filesystem aliases, not instruction precedence. Claude Code expands imports into its context and combines discovered `CLAUDE.md` files according to Claude's hierarchy. AGENTS.md-aware tools apply their own documented scoping rules. Verify effective context with the consuming tool when precedence matters.

**What if my source differs per project?**
Perfect -- put a `.agentlink.yaml` in each repo and choose the source you actually edit there.

**Can the source be `AGENTS.md` instead of `CLAUDE.md`?**
Yes. The source is *whatever you want to edit*. The others link to it.

**What happens when a new AI tool comes out?**
Just add its expected path to your config. If "SuperCoder AI" expects `.supercoder/prompts/main.md`, add that path and run `agentlink sync`. Directories are created automatically, symlink points to your source file. Zero code changes, zero updates needed. The built-in registry is frozen at v0.7.0, so new tools are not added to it.

**MCP / `.mcp.json`?**
Out of scope. Formats differ between tools; symlinking a single JSON to multiple consumers usually doesn't make sense.

**What about local models (Ollama, LM Studio, etc.)?**
Local model runners don't read AGENTS.md or any instruction file convention. The model itself has no filesystem protocol -- it depends on the harness. If a tool built on top of local models reads AGENTS.md or another instruction file, add its path to your config.

---

## Contributing

Agentlink is retired and no longer accepts feature requests, registry additions, or pull requests. Report security issues privately as described in [SECURITY.md](SECURITY.md). The project is MIT licensed, so forks are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## About

Maintained as a [Snap Synapse](https://snapsynapse.com/) project. Agentlink began as [martinmose/agentlink](https://github.com/martinmose/agentlink) by Martin Mose Facondini (MIT); upstream credit remains intact in [NOTICE](NOTICE). This repository is the canonical record of the project: its code, releases, security advisory, and documentation.
