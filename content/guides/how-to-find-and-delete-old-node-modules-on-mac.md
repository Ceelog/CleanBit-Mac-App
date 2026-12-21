---
title: How to Find & Delete Old node_modules on Mac Safely (2026)
description: Find and delete old node_modules folders on Mac safely without breaking active, Git-tracked, or pnpm projects. Includes read-only find/du, npkill & GUI.
target_query: delete node_modules mac
category: Developer Storage
date: 2026-11-21
updated: 2026-12-20
alt_slug: mac-delete-node-modules
image: /assets/screens/en-artifacts.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All measurements were taken on a real developer Mac.
---

**Yes—you can safely delete `node_modules` folders in inactive projects on a Mac as long as `package.json` and your lockfile remain intact and the folder is not tracked by Git.** You can list old folders read-only in Terminal with `find` and `du`, prune interactively with `npx npkill`, or inspect every project's size and last-modified date visually with a sandboxed Mac App Store tool like **CleanBit** ([Try CleanBit free on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free) that automatically skips Git-tracked files and moves selected build folders to the Trash.

> [!TIP]
> **Want to audit `node_modules`, `npm`, `pnpm`, and `Bun` storage read-only first?** Generate a zero-install inspection snippet with our [Mac Disk Check script generator](/tools/disk-check/), or inspect project build folders visually in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

If you build side projects or use AI coding tools like Claude Code, Cursor, or Codex, `node_modules` folders pile up quickly across dozens of repos and `git worktree` checkouts you no longer open (see our dedicated guides on [cleaning up leftover Claude Code and Codex git worktrees](/guides/claude-code-worktrees-disk-space-mac/) and [Claude Code, Cursor, and Codex disk space on macOS](/guides/claude-code-cursor-codex-disk-space-mac/)). On one developer Mac we measured (read-only `du` across the home folder, excluding `~/Library`), there were **314 `node_modules` folders occupying 66.8 GB** in total—alongside 9 `.venv` folders (**5.1 GB**), 8 `.build` folders (**2.5 GB**), a **7.69 GB** `pnpm` store, **4.38 GB** of `npm` cache, and **829.1 MB** of `Bun` cache. (Remember: `du` shows total space occupied, not what you should delete blindly.) Every machine varies widely, so start by measuring your own.

## 1. Measure how much space `node_modules` takes on your Mac

Before deleting anything, run a read-only command to list the largest top-level `node_modules` directories inside your home folder. Using `-prune` is important because it stops `find` from descending into nested `node_modules` directories and double-counting them:

```bash
find ~ \( -path ~/Library -o -path ~/.Trash -o -name .git \) -prune -o \
  -type d -name node_modules -prune -exec du -sh {} + 2>/dev/null \
  | sort -h | tail -25
```

To count how many `node_modules` directories exist in your workspace folder (for example `~/Projects`):

```bash
find ~/Projects -name node_modules -type d -prune | wc -l
```

## 2. Check when each project was last touched

Deleting `node_modules` in a project you are actively running will break your dev server until you reinstall. Filter by projects whose `node_modules` hasn't been modified in more than 60 days:

```bash
find ~/Projects -name node_modules -type d -prune -mtime +60 -exec du -sh {} + 2>/dev/null | sort -h
```

> [!WARNING]
> Always inspect the printed list before running any delete command. Never run recursive deletion directly on `~` without excluding `~/Library` and verifying no repository accidentally committed `node_modules` to Git.

## 3. When you should NOT delete `node_modules` blindly

- **Active projects**: Any project currently running a dev server, watcher, or build process.
- **Git-tracked `node_modules`**: Rare, but some legacy repositories commit vendored dependencies into Git. Check with `git ls-files node_modules | head` first.
- **Projects using `pnpm`**: `pnpm` hard-links files from its shared store (`~/Library/pnpm`) into each project's `node_modules`. Deleting one project's `node_modules` may not reclaim the full size shown by `du` until you run `pnpm store prune`.
- **Offline travel**: If you need to work on a project without internet access, keep its `node_modules` until you're back online.

## 4. Delete old `node_modules` safely from Terminal

Instead of permanently destroying directories with `rm -rf`, a safer habit on macOS is moving selected folders to the Trash or using `npx npkill` interactively inside a specific projects directory:

```bash
# Option A: Inspect and delete interactively inside a single folder
cd ~/Projects
npx npkill

# Option B: Reclaim unreferenced packages from the pnpm store
pnpm store prune
```

If you prefer deleting a single specific folder once you have verified the path:

```bash
rm -rf ~/Projects/old-demo/node_modules
```

## 5. Inspect and clean visually with CleanBit

I'm the developer of **CleanBit**, a sandboxed Mac App Store disk space cleaner for macOS 15+. If you don't want to write `find` commands or worry about wiping something Git tracks:

- **Build Artifacts** scans `node_modules`, `target`, `.build`, `.venv`, and `Pods` across the folders you grant (including `~/.claude/worktrees` and `~/.codex/worktrees`) and lists them by size alongside **when each project was last modified**.
- Anything tracked by Git is automatically skipped (including inside Git worktrees), and recently modified folders are flagged as in use.
- Project build folders are categorized as **Review** (never pre-selected) and are always **moved to the Trash**, so you can put them back if you need to.
- In Smart Scan, CleanBit also cleans `npm` (**4.38 GB** on our measured Mac), Yarn, and `Bun` (**829.1 MB**) caches, while listing your `pnpm` store (**7.69 GB**) as **Info Only** (never deleted directly) and reminding you to use `pnpm store prune`.
- **Honest sandbox limits**: CleanBit runs inside Apple's App Sandbox with no root access or background helper daemon, so it only scans folders you authorize and never touches system directories, APFS snapshots, or iCloud Drive synced files.

For other common macOS storage folders outside your project directories, see our guides on [clearing npm, Homebrew, pip, and uv package manager caches on a Mac](/guides/how-to-clear-package-manager-caches-mac/), [how to free up disk space on a Mac step by step](/guides/how-to-free-up-disk-space-on-mac/), [how to clear System Data on a Mac safely](/guides/mac-system-data-huge-how-to-clear/), [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/), [how to clear browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/), [whether Xcode `DerivedData` is safe to delete](/guides/is-xcode-deriveddata-safe-to-delete/), [deleting Xcode `iOS DeviceSupport` and `CoreSimulator` safely](/guides/ios-devicesupport-and-simulators-disk-space-mac/), or our comparisons of [Best Mac Developer Disk Cleaners (2026): Xcode, Node & CLI](/guides/best-developer-disk-cleaners-mac/) and [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/).

![CleanBit Build Artifacts view showing project folders, last modified dates, and Git-safe selection](/assets/screens/en-artifacts.webp "CleanBit Build Artifacts lists project build folders with last-modified times and moves removed folders to the Trash.")

**Pricing:** Unlimited Smart Scan, Build Artifacts, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store (v1.0.2, 9 languages, macOS 15+). Unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Frequently Asked Questions

### Is it safe to delete `node_modules` on a Mac?
Yes, as long as the project is not currently running and its `package.json` (and lockfile) is intact. You will simply need to run `npm install` (or your package manager's install command) the next time you work on that project.

### Why didn't my free disk space increase immediately after deleting `node_modules`?
Two common reasons: if you moved folders to the Trash, space isn't reclaimed until you empty the Trash; and if the project used `pnpm`, packages are hard-linked to the shared store—run `pnpm store prune` to free unreferenced packages. macOS may also hold purgeable space or APFS local snapshots temporarily.

### Does deleting `node_modules` affect global npm packages or Node.js itself?
No. Project-level `node_modules` folders only contain dependencies for that specific project. Your Node.js installation, global CLI tools, and source code remain untouched.
