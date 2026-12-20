---
title: Clean Up Claude Code & Codex Git Worktrees on Mac (2026)
description: How to remove leftover Claude Code and Codex git worktrees on Mac without losing code. Read-only du audit, git worktree remove/prune, and safe cleanup.
target_query: claude code worktree
category: AI & Developer Storage
date: 2026-11-24
updated: 2026-12-20
image: /assets/screens/en-artifacts.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All measurements were taken on a real developer Mac.
---

**To clean up Claude Code or Codex git worktrees safely on a Mac, audit them read-only with `git worktree list`, check `git status` for uncommitted edits, and remove finished checkouts with `git worktree remove <path>` followed by `git worktree prune`—never blind `rm -rf`.** Git shares commit history across worktrees, but every parallel coding-agent checkout duplicates untracked build directories (`node_modules`, Rust `target/`, Swift `.build/`, Python `.venv/`), which stay on disk until you remove the worktree or inspect and clear its build folders visually with a sandboxed Mac App Store tool like **CleanBit** ([Try CleanBit free on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).

> [!TIP]
> **Want a zero-install, read-only audit before removing any worktrees?** Build a safe Terminal inspection snippet with our [Mac Disk Check script generator](/tools/disk-check/), or inspect worktree build folders visually with **Build Artifacts** in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)** (Git-tracked files are skipped automatically and removed build folders always move to the Trash).

On one developer Mac we measured (read-only `du` across the home folder, excluding `~/Library`), project build artifacts alone occupied **66.8 GB across 314 `node_modules` folders**, **5.1 GB across 9 `.venv` folders**, and **2.5 GB across 8 `.build` folders**—alongside **`~/.codex` (4.8 GB)**, **`~/.claude` (1.5 GB)**, and **`~/.local/share/claude` (983 MB)**. (Remember: `du` shows total directory size occupied, not blind-delete totals.) Heavy parallel-agent users hit much steeper spikes: developers on `r/ClaudeCode` and `r/ClaudeAI` have reported leftover agent worktrees growing a single workspace to **95 GB**, and parallel Rust agent checkouts generating **10–40 GB `target/` folders** each until the startup disk ran nearly out of space.

## 1. Run a read-only audit of your worktrees first

Before deleting anything, measure where agent worktrees and their build folders actually sit on your Mac. The commands below are strictly read-only.

### Check worktree storage across common coding-agent locations

```bash
# Total disk usage in common agent worktree directories (read-only)
du -sh \
  ~/.claude/worktrees \
  ~/.codex/worktrees \
  ~/.cursor/worktrees 2>/dev/null

# Largest individual worktree folders inside ~/.claude/worktrees and ~/.codex/worktrees
du -sh ~/.claude/worktrees/* ~/.codex/worktrees/* 2>/dev/null | sort -h | tail -20
```

### List every Git worktree registered by a repository

Claude Code and other tools can also create worktrees inside a hidden folder inside the repo itself (such as `<repo>/.claude/worktrees`) or in a sibling folder next to your repo. Inside any repository, run:

```bash
cd ~/Repos/your-project
git worktree list
```

To see whether any worktrees are locked, detached, or already missing from disk (`prunable`), add `--porcelain`:

```bash
git worktree list --porcelain
```

### Find the biggest `node_modules`, `target`, and `.build` folders inside worktrees

```bash
find ~/.claude/worktrees ~/.codex/worktrees ~/.cursor/worktrees \
  \( -name node_modules -o -name target -o -name .build -o -name .venv \) \
  -type d -prune -exec du -sh {} + 2>/dev/null | sort -h | tail -25
```

> [!NOTE]
> `du` shows total directory size, not how much is safe to delete blindly. A worktree may still contain uncommitted edits or an unmerged branch—always verify Git status before removing the checkout itself.

## 2. Where Claude Code, Codex, and Cursor put worktrees

Different AI coding tools store isolated worktrees in different places, and each location behaves slightly differently when you audit or clean it:

| Location | Created by | What eats the space | Safe manual cleanup | CleanBit coverage |
|---|---|---|---|---|
| `~/.claude/worktrees` | Claude Code | Duplicated `node_modules`, `target/`, `.build/`, `.venv/` per worktree | `git worktree remove <path>` (or delete build dirs inside idle checkouts) | **Build Artifacts** scans this path by default, parses `.git` `gitdir:` to skip Git-tracked files, moves build folders to Trash |
| `<repo>/.claude/worktrees` | Claude Code (repo-local worktree mode) | Same per-task build folders inside a hidden repo subfolder | Run `git worktree list` and `git worktree remove <path>` inside the repo | **Manual only** (CleanBit skips hidden `.` subfolders during recursive traversal) |
| `~/.codex/worktrees` | OpenAI Codex app / CLI | Duplicated `node_modules`, Rust `target/`, Python `.venv/`, etc. | `git worktree remove <path>` or remove build folders in finished tasks | **Build Artifacts** scans this path by default, parses `.git` `gitdir:`, moves build folders to Trash |
| `~/.cursor/worktrees` (or `<repo>/.cursor/worktrees`) | Cursor parallel agents | Isolated checkouts with separate dependency and build trees | Run `git worktree list` / `git worktree remove <path>` or clear via Cursor | **Manual only** (not currently in CleanBit's default search roots) |
| Visible sibling worktrees (e.g., `~/Repos/app-feature-a`) | Manual `git worktree add` or custom agent scripts | Standard project build artifacts | `git worktree remove <path>` and `git worktree prune` | **Build Artifacts** scans visible home folders (excluding `Library`, `Movies`, `Pictures`, etc.) |
| `/private/tmp` | Agent-triggered temporary Xcode or test builds | Temporary `DerivedData` or sandboxed test artifacts | Reboot macOS or inspect `/private/tmp` when no builds are active | **Outside sandbox** (CleanBit runs in App Sandbox without root and cannot access `/private/tmp`) |

## 3. How to safely remove leftover Git worktrees (without losing work)

Never start with `rm -rf` on a worktree directory. Removing a worktree folder directly leaves stale metadata in `.git/worktrees/` and gives you zero warning if an agent left uncommitted edits behind.

### Step 1: Check for uncommitted changes and unmerged commits

For each worktree path printed by `git worktree list`, inspect its working tree before touching it:

```bash
# Check uncommitted or untracked files inside a specific worktree
git -C /path/to/worktree status --short

# From your main repo, see which branches have NOT been merged into main
git branch --no-merged main
```

If `git status --short` shows changes you want to keep, commit them or create a patch before removing the worktree.

### Step 2: Remove finished Claude Code or Codex worktrees with `git worktree remove`

Whether a checkout lives under `~/.claude/worktrees` or `~/.codex/worktrees`, `git worktree remove` refuses to delete a worktree that has modified or untracked files unless you pass `--force`, making it much safer than `rm -rf`:

```bash
# Run from your main repository directory (works for both Claude Code and Codex worktrees)
git worktree remove /path/to/old-worktree
```

If Git stops and prompts you to **inspect or clean up the working tree** (for example, `contains modified or untracked files, use --force to delete it`), do not pass `--force` blindly. First check `git -C /path/to/old-worktree status --short` to make sure no wanted source files or `.env` configs are sitting there. If the only leftover items are disposable build directories (such as `node_modules`, `target/`, or files copied by a `.worktreeignore` / setup script), delete the build folder or pass `--force` only after confirming no source edits remain:

```bash
# Only after confirming via `git status` that no wanted source changes remain
git worktree remove --force /path/to/old-worktree
```

### Step 3: Clean up stale Git metadata with `git worktree prune`

If you (or a coding agent) already deleted a worktree folder manually in Finder or with `rm -rf`, Git keeps dead administrative entries under `.git/worktrees/`. Preview what Git would prune first with `--dry-run`:

```bash
# Preview stale worktree references without changing anything
git worktree prune --dry-run --verbose

# Remove stale administrative entries
git worktree prune
```

### Step 4: Delete merged temporary branches safely

Use lowercase `-d` (never `-D` blindly)—Git will refuse to delete a branch if its commits are not yet merged:

```bash
git branch -d claude/old-feature-branch
```

### Option B: Keep the worktree, delete only its build folder

If you want to keep a paused worktree branch around for reference but reclaim the gigabytes immediately, delete only the regenerable build directory inside it:

```bash
# Example: clear Rust build output or Node dependencies inside a paused worktree
rm -rf /path/to/paused-worktree/target
# or
rm -rf /path/to/paused-worktree/node_modules
```

If your JS/TS projects use `pnpm`, also run `pnpm store prune` afterward so unreferenced hard-linked packages are freed from `~/Library/pnpm`.

> [!WARNING]
> **Avoid telling an AI coding agent to "clean up my disk" with shell access.** Developers on `r/ClaudeCode` have reported agents misclassifying source directories as disposable build caches and wiping them with `rm -rf`. Keep disk cleanup read-only first, use `git worktree remove` for checkouts, and prefer moving build folders to the Trash so you can put them back if needed.

## 4. How to prevent worktree disk bloat going forward

- **Prune right after merging**: Make `git worktree remove <path> && git worktree prune` part of your PR-merge habit instead of letting 20 parallel checkouts accumulate for months.
- **Share package stores where possible**: `pnpm` hard-links packages from a single content-addressable store (`~/Library/pnpm`), dramatically reducing real disk consumption across multiple worktrees compared to standard `npm install` copies. (Note that `du` still counts each worktree's hard-linked `node_modules` unless deduplicated.)
- **Share a Rust `CARGO_TARGET_DIR` (if appropriate)**: For Rust repos using parallel worktrees, pointing non-overlapping builds at a shared target cache—or running `cargo clean` when finishing a task—avoids keeping ten separate 15 GB `target/` folders on disk.
- **Watch the rest of your AI & developer footprint**: Worktrees are only one half of agent storage. See our related guides on [tracking down Claude Code, Cursor, and Codex sessions and model caches](/guides/claude-code-cursor-codex-disk-space-mac/), [finding and deleting old `node_modules` folders on a Mac](/guides/how-to-find-and-delete-old-node-modules-on-mac/), [how to clear System Data on a Mac safely](/guides/mac-system-data-huge-how-to-clear/), [how to free up disk space on a Mac step by step](/guides/how-to-free-up-disk-space-on-mac/), [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/), [cleaning Xcode `DerivedData`](/guides/is-xcode-deriveddata-safe-to-delete/), [clearing browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/), and our comparisons of [Best Mac Developer Disk Cleaners (2026)](/guides/best-developer-disk-cleaners-mac/) and [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/).

## 5. Inspect worktree build artifacts visually with CleanBit (and honest limits)

I'm the developer of **CleanBit**, a sandboxed Mac App Store disk space cleaner for macOS 15+. If you want to reclaim gigabytes from duplicated `node_modules`, Rust `target/`, Swift `.build/`, and Python `.venv/` folders across your projects and worktrees without risking source code:

- **Default worktree roots included**: CleanBit's **Build Artifacts** module scans visible folders in your home directory plus **`~/.claude/worktrees`** and **`~/.codex/worktrees`** (up to 6 levels deep), matching 26 project artifact types only when their companion project marker file is present (`package.json`, `Cargo.toml`, `Package.swift`, `pyproject.toml`, `Podfile`, etc.).
- **Native `.git` worktree parsing (`gitdir:`)**: In a Git worktree, `.git` is a text file pointing to `gitdir: ...` rather than a folder. CleanBit reads that `gitdir:` pointer and parses Git index formats v2, v3, and v4 directly inside the App Sandbox—skipping any directory containing Git-tracked files, and blocking the item if an index cannot be parsed.
- **AI session & package cache cleanup alongside worktrees**: In Smart Scan, CleanBit also flags old Claude Code binary versions (**1.03 GB** found / **667 MB** cleanable on our measured Mac), Claude Desktop cache, date-filtered Claude Code and Codex sessions (moved to Trash), and package caches (`uv` **13.82 GB**, `npm` **4.38 GB**, `Bun` **829.1 MB**), while listing `pnpm` store (**7.69 GB**) and local Hugging Face / Ollama / LM Studio models (**19.05 GB**) as **Info Only**.
- **Review-only and always moved to Trash**: Build artifacts are sorted by size, show when each project was last modified, are never pre-selected, and are **always moved to the Trash**. CleanBit removes only the disposable build folders—never your source code or the worktree checkout itself.
- **Honest boundaries**:
  - CleanBit does **not** run `git worktree remove` or delete Git branches—use Section 3 above when you want to remove the worktree checkout itself.
  - Default search roots do **not** currently include `~/.cursor/worktrees`, and recursive scanning skips nested hidden folders starting with `.` (such as `<repo>/.claude/worktrees` or `<repo>/.cursor/worktrees`), so audit those with `git worktree list`.
  - Because CleanBit runs inside Apple's App Sandbox with no root access or background helper daemon, temporary build copies inside `/private/tmp` remain outside its reach.

![CleanBit Build Artifacts view showing project build folders, last modified dates, and Git-safe selection](/assets/screens/en-artifacts.webp "CleanBit Build Artifacts inspects node_modules, target, and .build folders across projects and ~/.claude/worktrees, skipping Git-tracked directories and moving removed folders to the Trash.")

**Pricing:** Unlimited Smart Scan, Build Artifacts, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store (v1.0.2, 9 languages, macOS 15+). Unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Frequently Asked Questions

### Why do Claude Code worktrees take up so much disk space?
Git worktrees share your repository's `.git` object database, so source code and commit history take almost no extra space. The bloat comes from untracked dependencies and build caches—each parallel worktree installs its own `node_modules`, Rust `target/`, Swift `.build/`, or Python `.venv/`, multiplying disk usage by the number of active or forgotten worktrees.

### Is `git worktree remove` safer than `rm -rf`?
Yes. `git worktree remove <path>` refuses to delete a worktree if it has uncommitted changes or untracked files, and it cleans up the matching registration inside `.git/worktrees/`. Running `rm -rf` bypasses Git's safety checks and leaves stale worktree metadata behind until you run `git worktree prune`.

### What does `git worktree prune` actually delete?
`git worktree prune` does **not** delete live working directories or source files. It only removes stale administrative metadata files inside `.git/worktrees/` that point to worktree folders which were already deleted or moved manually. You can preview its actions safely with `git worktree prune --dry-run --verbose`.

### Can I delete `node_modules` or `target/` inside a worktree without deleting the worktree?
Yes, as long as no dev server, watcher, or coding agent is currently running in that worktree. Removing only `node_modules`, `target/`, or `.build/` keeps your branch, uncommitted source files, and Git worktree intact—you just re-run `npm install` or `cargo build` if you return to that worktree later.

### Does CleanBit scan Claude Code and Codex worktrees?
CleanBit's **Build Artifacts** module scans `~/.claude/worktrees`, `~/.codex/worktrees`, and visible home folders for disposable build directories (`node_modules`, `target`, `.build`, `.venv`, etc.), parses `.git` `gitdir:` pointers to skip Git-tracked files, and moves selected build folders to the Trash. It does not remove Git worktree checkouts or branches themselves, and currently does not auto-scan `~/.cursor/worktrees` or hidden repo subfolders like `<repo>/.claude/worktrees`.
