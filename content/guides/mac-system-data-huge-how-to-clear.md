---
title: How to Clear System Data on Mac: Fix Huge Storage (2026)
description: Mac System Data too large (80–200+ GB)? Clear user caches in Finder without Terminal, audit APFS snapshots & coresymbolicationd, and compare safe tools.
target_query: how to clear system data on mac
category: Mac Storage
date: 2026-12-06
updated: 2026-12-25
alt_de: mac-systemdaten-und-cache-sicher-loeschen
alt_ja: mac-system-data-huge-how-to-clear
image: /assets/screens/en-space.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All storage measurements were taken on a real developer Mac.
---

**To clear huge "System Data" on a Mac safely, split what you can remove inside your home folder (`~/Library/Caches`, uninstalled app leftovers, old `.dmg` installers, and Xcode/developer caches) from what macOS manages itself (APFS local Time Machine snapshots, pending macOS updates, and `/System/Library/Caches`).** Start with the 5 no-Terminal Finder steps below—or inspect everything visually first with a sandboxed Mac App Store cleaner like **CleanBit** ([Try CleanBit free on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free) so every item shows what it is before you confirm. Never run blind `sudo rm -rf` on `/System` or root `/Library` folders.

When **System Settings → General → Storage** shows 80 GB, 150 GB, or 200+ GB of gray **System Data** on a MacBook or desktop Mac, the biggest mistake is assuming one button or one Terminal command clears all of it. Separating **user-space clutter** from **OS-managed storage** prevents broken apps and tells you within two minutes where the missing gigabytes actually live.

> [!TIP]
> **Want to see where your home-folder gigabytes went without deleting anything?** Use our zero-install, 100% read-only [Mac Disk Check audit script generator](/tools/disk-check/) (includes `du`, `tmutil listlocalsnapshots /`, and `symbolscache status`—zero delete commands), or run a free **Smart Scan** and **Space Analysis** in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## What Actually Lives Inside macOS "System Data"?

Apple does not show a breakdown inside the **System Data** bar, which is why it feels like a black box. In practice, almost every "huge System Data" Mac falls into three distinct layers:

| Layer | Common Culprits | Where It Lives | Safe to Clear? | Can Sandboxed App Store Tools Clean It? |
|---|---|---|---|---|
| **Everyday user-space clutter** | App & browser caches, uninstalled app leftovers, app logs, Mail/Messages attachments, old `.dmg`/`.pkg` installers | `~/Library/Caches`, `~/Library/Application Support`, `~/Library/Containers`, `~/Library/Logs`, `~/Downloads` | **Yes** (quit running apps first; verify before deleting app data) | **Yes** (inside user-authorized folders; Trash/Safari/other containers with optional Full Disk Access) |
| **Developer & AI coding clutter** | Xcode `DerivedData`, old `iOS DeviceSupport`, `CoreSimulator/Devices`, `npm`/`uv`/`Homebrew` caches, `node_modules`, Claude Code / Codex sessions, Docker `Docker.raw`, local LLM weights | `~/Library/Developer`, `~/.npm`, `~/Library/Caches/uv`, `~/.claude`, `~/.codex`, project folders, `~/.cache/huggingface` | **Mostly yes** (use native CLI for Docker & `pnpm` store; keep local AI models unless you intend to re-download them) | **Yes for caches, artifacts & sessions** (CleanBit lists local AI models, `pnpm` store & Docker disk images as **Info Only**) |
| **macOS system-managed & root-only files** | **APFS local Time Machine snapshots**, pending macOS software updates, `/private/tmp`, root-owned `/System/Library/Caches/com.apple.coresymbolicationd/data`, iCloud Drive cached downloads | Outside your home folder (APFS volume metadata, `/System/Library/Caches`, `/Library/Caches`) | **Do not `rm -rf`** — let macOS reclaim snapshots, finish updates/reboot, use Finder "Remove Download" for iCloud, or Apple's `symbolscache` tool | **No** — strictly outside Apple's App Sandbox (no sandboxed Mac App Store app can or should claim to delete these) |

## Real Numbers from One Developer Mac

To show how quickly user-space files inflate what people perceive as "System Data" or "Other" storage, here is what we measured on **one developer Mac** (read-only engine scan plus separate `du` totals):

- **CleanBit read-only Smart Scan engine** discovered **201.23 GB** across built-in rules and marked **130.22 GB** as safely cleanable in 11.6 seconds:
  - **Everyday caches:** **9.26 GB** of user App Caches (`~/Library/Caches`) + **5.06 GB** of Chrome Disk Cache
  - **Xcode & iOS Simulators:** **35.66 GB** of `DerivedData`, **47.41 GB** of old `iOS DeviceSupport` (**33.19 GB** cleanable while keeping the 2 newest), **47.94 GB** of Simulator device caches (**22 GB** cleanable from shut-down simulators while active ones stayed locked), and **2.66 GB** of Xcode Archives (Review tier)
  - **Package managers:** **17.46 GB** of `uv` cache, **4.7 GB** of `npm` cache, **829.1 MB** of Bun cache, **629.2 MB** of Swift Package Manager cache (**563 MB** cleanable), **406.2 MB** of Homebrew downloads, and **8.32 GB** of `pnpm` store (listed as Info Only—clean with `pnpm store prune`)
  - **AI coding tools & models:** **1.03 GB** of old Claude Code versions (**667 MB** cleanable), **57.5 MB** of Claude Desktop cache, and **19.05 GB** of Hugging Face models (listed as Info Only, never deleted)
- **Separate `du` totals on the same Mac** (total directory size occupied, not blind-delete totals): **68.8 GB** across 318 `node_modules` folders, **73.8 GB** in `CoreSimulator/Devices`, **6.6 GB** in VS Code Application Support, **5.0 GB** in `~/.codex`, and **1.5 GB** in `~/.claude`.

Even if you are not a developer, everyday caches, browser profiles, uninstalled app folders in `~/Library/Application Support`, and forgotten Messages/Mail attachments routinely add up to 20–60 GB on their own.

## Part 1: Clear System Data Without Terminal (Finder & System Settings)

If you prefer not to open Terminal, work through these five graphical steps in order. Nothing here requires administrator passwords or risky system edits.

### Step 1: Wait for Storage Settings to finish calculating and check Apple's built-in categories

1. Open **System Settings → General → Storage** and wait 2–3 minutes—macOS often dumps uncategorized space into **System Data** temporarily while Spotlight finishes indexing.
2. Click the info (`i`) icon beside **Documents** to sort large files and old downloads by size.
3. Click the info (`i`) icon beside **Messages** and **Mail** to remove huge video attachments you no longer need.
4. Enable **Empty Trash Automatically** (after 30 days), and manually empty your **Trash** now if it is holding old files.

### Step 2: Remove old installers from Downloads

Software installers you already ran (`.dmg`, `.pkg`, `.iso`, `.xip`) often sit in `~/Downloads` at 500 MB–10 GB apiece:

1. Open **Finder → Downloads** and press `Command + 2` (List view).
2. Sort by **Size** or search `.dmg` / `.pkg` inside Downloads.
3. Move unneeded installers to the **Trash** (`Command + Delete`), then empty the Trash.

### Step 3: Safely inspect `~/Library/Caches` and `~/Library/Application Support` in Finder

1. Quit all open apps first (`Command + Q`) so no app is actively writing to its cache.
2. In **Finder**, press `Shift + Command + G` (Go to Folder), type `~/Library/Caches`, and press **Return**.
3. Switch to List view (`Command + 2`), press `Command + J`, and check **Calculate all sizes**.
4. Sort by **Size** and select only large third-party app cache folders whose apps are **not running**—skip `com.apple.*` folders, password managers, cloud sync apps, and anything you do not recognize. Press `Command + Delete` to move them to the **Trash** (so you can right-click → **Put Back** if anything looks wrong), then relaunch apps before emptying the Trash. See our dedicated guide on [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/) for exact folder rules.
5. Repeat `Shift + Command + G` for `~/Library/Application Support` **only to spot huge folders belonging to apps you already uninstalled** (for example, old video editors, games, or Adobe/Steam leftovers). Do not delete folders belonging to apps you still use.

### Step 4: Offload local iCloud Drive downloads (without deleting from iCloud)

If you use **iCloud Drive** and see local storage shrinking even though files are "in the cloud," open **Finder → iCloud Drive**, find large folders you do not need offline, right-click, and choose **Remove Download** (never *Move to Trash*, which deletes the file everywhere).

### Step 5: Finish pending macOS updates, plug in Time Machine, and restart

- **Pending macOS updates** can hold 10–20 GB inside System Data until you install the update and restart.
- If you use **Time Machine**, plug in your backup drive and let a backup finish so macOS can flush queued **APFS local snapshots**.
- **Restart your Mac** afterward—macOS clears `/private/tmp` and temporary swap files on reboot.

## Part 2: Read-Only Terminal Audit for Hidden Culprits (Snapshots, `coresymbolicationd`, and Dev Bloat)

If System Data is still unexpectedly massive after Part 1—especially if Finder totals and Storage Settings disagree by 50–200 GB—run these **100% read-only** commands in Terminal. None of them delete or modify anything.

### 1. Check APFS local Time Machine snapshots

```bash
# List local APFS snapshots (read-only)
tmutil listlocalsnapshots /
```

If you see dozens of `com.apple.TimeMachine.*` snapshots, they often account for huge System Data totals right after you deleted large files (because the snapshot still references the deleted blocks). macOS automatically purges local snapshots when free disk space drops, or you can ask macOS to thin them gently:

```bash
# Optional: ask macOS to reclaim up to 20 GB of local snapshots safely
tmutil thinlocalsnapshots / 20000000000 1
```

### 2. Check the root-only `coresymbolicationd` cache blind spot (no `sudo` needed)

On developer and testing Macs, repeated app crashes or Swift/Xcode exit tests can silently balloon `/System/Library/Caches/com.apple.coresymbolicationd/data` to **100–200+ GB**. Because that directory is owned by `root`, normal user `du` commands and sandboxed apps cannot see inside it—making hundreds of gigabytes vanish into **System Data** with no visible folder in your home directory.

You can check its size **without** `sudo` using Apple's built-in `symbolscache` utility:

```bash
# Read-only check of macOS coresymbolicationd symbol cache (no root required)
symbolscache status
```

If `symbolscache status` reports a normal size (a few hundred MB), leave it alone. Only if it reports tens or hundreds of gigabytes of bloated crash symbols should you clear it with Apple's built-in command (`sudo symbolscache delete`) and reboot.

### 3. Check for shadowed `/Volumes` mount points from disconnected backup drives

Another edge case that produces **hundreds of gigabytes of "hidden" System Data**—even when admin disk visualizers show unaccounted space—is a stale directory left inside `/Volumes` after an external Time Machine or backup drive disconnected mid-write. If a backup script or app writes to `/Volumes/MyBackup` while the external drive is unplugged, macOS writes those files onto your internal startup SSD; the next time you plug the drive in, macOS mounts the external drive on top of that path, hiding the internal files completely.

With **external backup drives safely ejected and unplugged**, run a read-only listing:

```bash
# Read-only check for unexpected real folders inside /Volumes (unplug external drives first)
ls -la /Volumes
```

On a Mac with no external drives attached, `/Volumes` should normally show only a symlink to `/` (your startup volume). If you see a plain directory named after a disconnected external drive holding gigabytes of stale files, verify its contents carefully before removing it—or run **Disk Utility → First Aid** on the APFS container if `/Volumes` is clean and massive hidden space still remains. Sandboxed Mac App Store cleaners intentionally cannot inspect or modify `/Volumes` mount points or APFS volume structures.

### 4. Find the largest folders inside your `~/Library` (read-only)

```bash
# Top 15 largest folders inside your user Library (read-only)
du -sh ~/Library/* 2>/dev/null | sort -hr | head -15
```

If `~/Library/Developer`, `~/Library/Caches`, or `~/Library/Containers` dominates the output, follow our targeted guides for [Xcode `DerivedData`](/guides/is-xcode-deriveddata-safe-to-delete/), [`iOS DeviceSupport` and Simulators](/guides/ios-devicesupport-and-simulators-disk-space-mac/), [old `node_modules` folders](/guides/how-to-find-and-delete-old-node-modules-on-mac/), [leftover Claude Code git worktrees](/guides/claude-code-worktrees-disk-space-mac/), or [Claude Code, Cursor, and Codex storage](/guides/claude-code-cursor-codex-disk-space-mac/).

## Part 3: Inspecting and Cleaning the User-Space Portion Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI disk cleaner distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—no root password, no persistent background helper daemon, and Full Disk Access strictly optional.

Instead of lumping files into an opaque "System Junk" number, CleanBit lets you tackle the user-space portion of System Data in three transparent steps:

1. **Run a free Smart Scan:** Every category is grouped into **Recommended** (rebuilds automatically—user app caches with running apps locked, browser caches without touching cookies/passwords, Xcode `DerivedData`, old `iOS DeviceSupport`, shut-down simulator caches, 12+ package manager caches, old Claude Code versions), **Review** (never pre-selected; **always moved to the Trash**—old `.dmg`/`.pkg` installers, uninstalled app leftovers, Git-aware `node_modules`/`target`/`.build`/`.venv`, and date-filtered Claude Code/Codex sessions), and **Info Only** (local AI models, hard-linked `pnpm` store, Docker disk images—shown for visibility, never deletable).
2. **Drill down in Space Analysis:** Use CleanBit's tree-view **Space Analysis** (plus **Large Files** and byte-identical **Duplicates**) to visually locate multi-gigabyte folders inside your home directory without typing a single Terminal command.
3. **Verify on the Confirmation Sheet:** Before removing anything, CleanBit splits how much moves to the **Trash** versus what is **permanently deleted**, and re-verifies paths, file identities, and running-app locks immediately before cleanup.

![CleanBit Space Analysis tree view showing largest folders inside the home directory](/assets/screens/en-space.webp "CleanBit Space Analysis drills down folder by folder inside your home directory so you can spot oversized user-space data visually.")

![CleanBit confirmation sheet separating Trash items from permanent deletions before cleanup](/assets/screens/en-confirm.webp "Every Review item, build folder, AI session, and uninstalled app moves to the Trash—and CleanBit shows the exact split before you confirm.")

**Pricing:** Unlimited Smart Scan, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store with no account required. Continued unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase).

> [!NOTE]
> **Honest Sandbox Boundaries — What CleanBit Cannot Clean:** Because CleanBit stays inside Apple's App Sandbox without root privileges, it **cannot and does not** delete **APFS local Time Machine snapshots**, pending macOS software updates, `/System/Library/Caches` (including `com.apple.coresymbolicationd`), `/Library/Caches`, `/private/tmp`, or iCloud Drive synced files. CleanBit is strictly a local disk space cleaner and makes no memory, performance, or security-scanning claims.

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Related Guides & Comparisons

- Looking for a step-by-step storage check, full cleanup checklist, oversized files, or byte-identical duplicates? Follow [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/), [How to Free Up Disk Space on Mac & MacBook (2026 Guide)](/guides/how-to-free-up-disk-space-on-mac/), [How to Find Large Files on Mac & Delete Safely (2026)](/guides/how-to-find-large-files-on-mac/), and [Find & Delete Duplicate Files on Mac Safely (2026 Guide)](/guides/how-to-find-and-remove-duplicate-files-on-mac/).
- Need to pick a safe Mac disk cleaner across App Store, one-time purchase, developer, or free options? Compare them in [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/), [Best Mac Developer Disk Cleaners (2026): Xcode, Node & CLI](/guides/best-developer-disk-cleaners-mac/), [Best CleanMyMac Alternatives (2026): Free & One-Time Apps](/guides/best-cleanmymac-alternatives-mac/), [Best Mac Disk Space Analyzers & DaisyDisk Alternatives](/guides/best-mac-disk-space-analyzers-daisydisk-alternatives/), and [Best Free Mac Cleaners (2026)](/guides/best-free-mac-cleaners/).
- Want exact rules on caches, package managers, uninstall leftovers, or browser storage? See [Is `~/Library/Caches` Safe to Delete on Mac? (2026 Guide)](/guides/is-it-safe-to-delete-library-caches-mac/), [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/), [Uninstall Apps on Mac Completely & Clear Leftovers (2026)](/guides/how-to-uninstall-apps-on-mac-completely/), and [Clear Browser Cache on Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/).
- Want to audit your drive from Terminal right now with zero installs? Generate a custom read-only script with the [Mac Disk Check Audit Generator](/tools/disk-check/).
- Looking for another language? Read [Mac Systemdaten bereinigen & Cache sicher leeren (Deutsch)](/de/guides/mac-systemdaten-und-cache-sicher-loeschen/) or [Mac の「システムデータ」を減らす安全な方法（日本語）](/ja/guides/mac-system-data-huge-how-to-clear/).

## Frequently Asked Questions

### Why is "System Data" on my Mac over 100 GB?
macOS puts everything outside Apple's named categories (Applications, Documents, Photos, Mail) into **System Data**. When it climbs past 100 GB, the top causes are usually a mix of **APFS local Time Machine snapshots**, large `~/Library/Caches` or `~/Library/Application Support` folders (including uninstalled app leftovers and Messages/Mail caches), **Xcode simulators & `DerivedData`**, Docker disk images or local AI models, pending macOS updates, or a bloated root-only `/System/Library/Caches/com.apple.coresymbolicationd` symbol cache on crash-heavy Macs.

### Is it safe to delete System Data on a Mac?
Never delete system folders (`/System`, `/Library/Caches`, `/private/var`) blindly—that can break macOS. It **is** safe to remove verified user-space clutter inside your home folder (`~/Downloads` installers, non-running third-party folders inside `~/Library/Caches`, leftovers from apps you already uninstalled, and rebuildable Xcode or package caches), especially when you move review items to the Trash first so you can put them back if needed.

### Why does System Data stay huge even after I empty the Trash?
Two common reasons: first, **APFS local snapshots** continue holding onto disk blocks for files you recently deleted until Time Machine completes a backup or macOS automatically thins snapshots as free space runs low; second, **Storage Settings** relies on Spotlight indexing and can take several minutes (or a restart) to recalculate categories accurately.

### How do I check if APFS snapshots or `coresymbolicationd` are behind my huge System Data?
Run two 100% read-only Terminal commands that need no `sudo` password: `tmutil listlocalsnapshots /` lists local Time Machine snapshots, and `symbolscache status` reports the size of the root-owned `com.apple.coresymbolicationd` cache. Neither command deletes anything.

### Can a Mac App Store disk cleaner remove APFS snapshots or `/System/Library/Caches`?
No. Every Mac App Store utility runs inside Apple's **App Sandbox** without root privileges, so it cannot touch APFS local snapshots, pending macOS updates, or `/System/Library/Caches`. Sandboxed tools like **CleanBit** focus on the user-space portion inside your home folder—where caches, leftovers, installers, Xcode/developer artifacts, and AI sessions live—and are transparent about leaving OS-managed storage to macOS.

### Does clearing System Data make my Mac faster?
Clearing caches or snapshots does not "free RAM" or boost CPU speed on a healthy Mac—in fact, apps may open slightly slower once while rebuilding caches. Where reclaiming System Data genuinely helps is when your startup SSD is critically full (under ~10–15% free space), because macOS needs breathing room for virtual memory swap files, app updates, and normal file operations.
