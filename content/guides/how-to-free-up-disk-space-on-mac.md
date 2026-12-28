---
title: How to Free Up Disk Space on Mac & MacBook (2026 Guide)
description: Free up disk space on Mac or MacBook safely in 6 Finder steps—no Terminal needed. Clear installers, caches, app leftovers & dev bloat with real Mac data.
target_query: how to free up disk space on mac
category: Mac Storage
date: 2026-12-13
updated: 2026-12-23
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All storage measurements were taken on a real developer Mac.
---

**To free up disk space on a Mac safely, start with Apple's built-in Storage settings, empty the Trash, delete old `.dmg` and `.pkg` installers in Downloads, remove unused apps along with their `~/Library` leftovers, and offload local iCloud Drive downloads—before touching any caches or Terminal commands.** If you prefer to inspect everything visually in one place rather than hunting folder by folder, you can also run a free read-only scan with a Mac App Store–sandboxed tool like **CleanBit** ([Try CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free), where every item explains what it is and what happens before you confirm.

When your MacBook warns **"Your disk is almost full"** or refuses to install a macOS update, the temptation is to delete random folders in `~/Library` or run aggressive `sudo` commands copied from forums. In practice, 80% of recoverable space comes from predictable, low-risk buckets that you can clear safely without risking system stability or personal files.

> [!TIP]
> **Want to audit where your gigabytes went before deleting a single file?** Generate a zero-install, 100% read-only Terminal inspection script with our [Mac Disk Check tool](/tools/disk-check/), or scan your folders visually with **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## Where Mac Disk Space Actually Goes (Priority Map)

Work from top to bottom. Starting with low-risk, high-yield items prevents accidental data loss and usually recovers 15–100+ GB right away:

| Priority | Storage Bucket | Typical Space | Risk Level | Best Method |
|---|---|---:|---|---|
| **1** | Trash, old `.dmg`/`.pkg`/`.iso` installers in `~/Downloads`, huge Messages/Mail attachments | 5–40 GB | **Very Low** | Finder + System Settings → Storage |
| **2** | Forgotten large files (exports, screen recordings, archives) & byte-identical duplicates | 5–80 GB | **Low** (verify before deleting) | Finder Search / Space Analysis |
| **3** | Unused apps + leftover folders in `~/Library/Application Support` & `Caches` | 2–30 GB | **Low–Medium** (move to Trash first) | Official uninstaller / Finder / App Uninstaller |
| **4** | Non-running app & browser caches (`~/Library/Caches`, Chrome/Safari disk cache) | 3–15 GB | **Low** (quit apps first; rebuilds automatically) | Finder or sandboxed cleaner |
| **5** | Local iCloud Drive downloads (files already synced to iCloud) | 5–100+ GB | **Very Low** (use *Remove Download*, never *Move to Trash*) | Finder → iCloud Drive |
| **6** | Developer & AI coding caches (Xcode `DerivedData`, Simulators, `node_modules`, `npm`/`uv`, Claude/Codex sessions) | 20–150+ GB | **Low–Medium** (skip Git-tracked files; use native CLI for `pnpm`/Docker) | Targeted CLI or developer-aware cleaner |
| **7** | APFS local Time Machine snapshots, pending macOS updates, `/System/Library/Caches` | 10–80 GB | **Do not `rm -rf`** | Finish Time Machine backup / install updates / reboot |

## Real Numbers from One Developer Mac

To show how fast everyday caches and developer directories stack up on a real machine, here is what we measured on **one developer Mac** (read-only CleanBit scan engine plus separate `du` directory totals—note that `du` shows total folder footprint, not what should be blindly deleted):

- **CleanBit read-only Smart Scan engine:** Discovered **201.23 GB** across built-in rules and flagged **130.22 GB** as safely cleanable in 11.6 seconds, including:
  - **Everyday user caches & browsers:** **9.26 GB** across 79 user `App Caches` (`~/Library/Caches`) and **5.06 GB** of Chrome Disk Cache
  - **Xcode & iOS Simulators:** **35.66 GB** of `DerivedData`, **47.41 GB** of `iOS DeviceSupport` (**33.19 GB** cleanable while keeping the 2 newest), and **47.94 GB** of Simulator device caches (**22 GB** cleanable)
  - **Package managers & AI tools:** **17.46 GB** of `uv` cache, **4.7 GB** of `npm` cache, **829.1 MB** of Bun cache, **406.2 MB** of Homebrew downloads, **1.03 GB** of old Claude Code versions (**667 MB** cleanable), plus **8.32 GB** `pnpm` store and **19.05 GB** Hugging Face models (both **Info Only**, never deleted)
- **Separate `du` directory totals on the same Mac:** **68.8 GB** across 318 `node_modules` folders, **73.8 GB** in `CoreSimulator/Devices`, **44.2 GB** in `iOS DeviceSupport`, **33.2 GB** in `DerivedData`, **17.7 GB** in `~/.cache/huggingface`, **16.3 GB** in `uv` cache, **6.6 GB** in VS Code `Application Support`, and **5.0 GB** in `~/.codex`.

Even on a non-developer Mac used mainly for office work, browsing, design, or study, old `.dmg` installers, browser caches, Messages video attachments, unused apps, and forgotten exports routinely tie up 20–60 GB.

## Part 1: Free Up Disk Space Without Terminal (6 Graphical Steps)

These six steps use only **System Settings** and **Finder**. No Terminal commands and no administrator passwords are required for standard cleanup.

### Step 1: Audit Apple's built-in Storage panel and empty the Trash

1. Open **System Settings → General → Storage** and give macOS 2–3 minutes to finish calculating categories.
2. Empty your **Trash** (right-click the Trash icon in the Dock → **Empty Trash**)—deleted files keep occupying full disk space until the Trash is emptied.
3. Click the info (`i`) icon beside **Messages** and **Mail** to sort large video or photo attachments and delete ones you no longer need.
4. Click the info (`i`) icon beside **Documents** → **Large Files** and **Downloads** to spot oversized files immediately.
5. Turn on **Empty Trash Automatically** (clears items older than 30 days) if you tend to forget.

### Step 2: Delete old installers sitting in `~/Downloads`

Almost every Mac accumulates gigabytes of `.dmg`, `.pkg`, `.iso`, and `.xip` installers from apps that were installed months ago:

1. Open **Finder → Downloads** and switch to List view (`Command + 2`).
2. Click the **Size** column header to bring the largest files to the top (or search `.dmg` / `.pkg` inside Downloads).
3. Move finished installers to the **Trash** (`Command + Delete`), then empty the Trash.

### Step 3: Find forgotten large folders and files in Finder

1. Open **Finder**, go to your Home folder (`Shift + Command + H`), and switch to List view (`Command + 2`).
2. Press `Command + J` (Show View Options) and check **Calculate all sizes**.
3. Wait a moment for folder sizes to populate, then sort by **Size** to spot oversized exports, old zip archives, screen recordings, or duplicate media folders.
4. To search specifically for large files across your home folder, press `Command + F`, set the scope to your Home folder, click the filter dropdown → **Other…** → **File Size**, and choose **is greater than 500 MB** (or **1 GB**). For hidden `~/Library` filters, read-only `find`/`du` commands, and multi-file folder traps, see our dedicated guide on [how to find large files on a Mac](/guides/how-to-find-large-files-on-mac/).

### Step 4: Uninstall unused apps cleanly (not just the `.app` icon)

Dragging an app to the Trash leaves behind `~/Library/Application Support`, `~/Library/Caches`, and `~/Library/Containers` folders—which for Electron apps, creative suites, IDEs, or messaging apps can easily stay at 2–10+ GB:

1. Quit the app completely (`Command + Q`), including any menu bar helpers.
2. If the app came from a `.pkg` installer (Adobe, Office, VPNs, Docker, drivers), run its built-in vendor uninstaller first.
3. Otherwise, move the `.app` bundle to the Trash, then press `Shift + Command + G` in Finder to inspect `~/Library/Application Support` and `~/Library/Caches` for folders matching that exact uninstalled app—always moving them to the Trash first so you can right-click → **Put Back** if needed.

For exact safety rules and bundle-ID checks, see our full guide on [how to uninstall apps on a Mac completely](/guides/how-to-uninstall-apps-on-mac-completely/).

### Step 5: Clear safe user-space app and browser caches

1. Quit all open browsers and heavy apps first (`Command + Q`) so no app is writing to its cache.
2. In **Finder**, press `Shift + Command + G`, type `~/Library/Caches` (make sure you include the `~`), and press **Return**.
3. Turn on **Calculate all sizes** (`Command + J`), sort by **Size**, and move only large **third-party, non-running** app cache folders to the **Trash**—skip all `com.apple.*` folders, password managers, cloud sync apps, and anything you do not recognize.
4. Use your apps normally for a day before emptying the Trash. Note that clearing browser disk caches does **not** remove bookmarks or saved passwords if you avoid deleting profile/cookie folders.

See our detailed breakdowns on [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/) and [how to clear browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/) before cleaning manually.

### Step 6: Offload local iCloud Drive downloads and finish pending macOS updates

- **iCloud Drive:** Open **Finder → iCloud Drive**, find large synced folders you do not need offline, right-click, and choose **Remove Download**. **Never choose Move to Trash**—that deletes the file from iCloud and every synced Apple device.
- **Pending updates & swap files:** Check **System Settings → General → Software Update** to finish any downloaded macOS update, plug in your Time Machine drive if you use one, and **restart your Mac** so macOS clears temporary swap files and `/private/tmp`.

## Part 2: Read-Only Terminal Audit (For Developers & Power Users)

If your storage is still tight—especially if you use Xcode, Node.js, Python, Docker, or AI coding tools—run these **100% read-only** commands first to see exactly what is taking space before deleting anything:

```bash
# 1. Top-level footprint of your home directory (read-only)
du -sh ~/* 2>/dev/null | sort -hr | head -n 15

# 2. Largest subfolders inside ~/Library (read-only)
du -sh ~/Library/* 2>/dev/null | sort -hr | head -n 15

# 3. Common developer & AI coding directories (read-only)
du -sh ~/Library/Developer/Xcode/DerivedData \
       ~/Library/Developer/Xcode/"iOS DeviceSupport" \
       ~/Library/Developer/CoreSimulator/Devices \
       ~/.npm ~/Library/Caches/uv ~/.cache/huggingface \
       ~/.claude ~/.codex 2>/dev/null | sort -hr

# 4. Check APFS local Time Machine snapshots (read-only, no sudo)
tmutil listlocalsnapshots /
```

Depending on what shows up at the top:

- **Xcode `DerivedData` / Simulators / `iOS DeviceSupport`:** Follow [Is Xcode DerivedData Safe to Delete?](/guides/is-xcode-deriveddata-safe-to-delete/) and [iOS DeviceSupport and Simulators Taking 40 GB?](/guides/ios-devicesupport-and-simulators-disk-space-mac/).
- **Old `node_modules`, package caches, or Git worktrees:** Follow [How to Find and Delete Old `node_modules` Folders on a Mac](/guides/how-to-find-and-delete-old-node-modules-on-mac/), [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/), and [Clean Up Claude Code & Codex Git Worktrees on Mac (2026)](/guides/claude-code-worktrees-disk-space-mac/).
- **AI coding tools (Claude Code, Cursor, Codex):** Follow [Claude Code, Cursor and Codex Eating Disk Space on Your Mac?](/guides/claude-code-cursor-codex-disk-space-mac/).
- **`pnpm` store or Docker:** Use their native commands (`pnpm store prune` and `docker system df` / `docker system prune`) rather than deleting internal store folders manually.
- **Huge gray "System Data" bar:** Follow [Mac "System Data" Is Huge: What It Is and How to Clear It Safely](/guides/mac-system-data-huge-how-to-clear/).

## What NOT to Delete When Clearing Mac Disk Space

Avoid these four traps—none of them require third-party "deep system cleaners":

- **Never delete `/System`, `/Library/Caches`, or `/private/var`:** These belong to macOS; removing them can break apps or macOS itself.
- **Never `rm -rf` APFS local snapshots:** macOS automatically purges local Time Machine snapshots when free space drops or once a Time Machine backup completes.
- **Never delete synced iCloud Drive files via Trash:** Always use Finder's **Remove Download** so the cloud copy stays intact.
- **Be cautious with local AI model folders (`~/.cache/huggingface`, Ollama, LM Studio):** Deleting model weights frees 10–100+ GB, but you will have to re-download gigabytes later—only delete models you intentionally no longer use.

## Part 3: Free Up Mac Disk Space Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI disk cleaner distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—no root password, no background helper daemon, and Full Disk Access strictly optional.

Instead of hiding files behind an opaque "System Junk" score, CleanBit lets you inspect and reclaim user-space storage in three transparent steps:

![CleanBit Smart Scan showing three safety tiers and per-item explanations before cleaning](/assets/screens/en-smart-scan.webp "CleanBit Smart Scan groups results into Recommended, Review, and Info Only—with plain-language impact notes on every item.")

1. **Run a free Smart Scan:** Results are separated into **Recommended** (rebuildable caches—app caches with running apps automatically locked, browser disk caches without touching cookies/history/passwords, Xcode `DerivedData`, old `iOS DeviceSupport`, shut-down simulator caches, 12+ package manager caches, old Claude Code versions), **Review** (never pre-selected; **always moved to the Trash**—old Downloads installers, uninstalled app leftovers, Git-safe `node_modules`/`target`/`.build`/`.venv`, date-filtered Claude Code & Codex sessions), and **Info Only** (local AI models, hard-linked `pnpm` store, Docker disk images—shown for awareness, never deletable). In **v1.0.2**, you can also clean individual groups one at a time.
2. **Spot hidden giants in Space Analysis, Large Files, Duplicates & App Uninstaller:** Drill down folder by folder in tree-view **Space Analysis**, filter old **Large Files**, find byte-identical **Duplicates** (always keeping at least one copy), or remove apps with their `~/Library` leftovers while personal data stays unchecked by default.
3. **Check the Confirmation Sheet before anything moves:** CleanBit displays the exact split between items **moving to the Trash** and items **permanently deleted**, and re-verifies paths, running-app locks, and cloud-sync status immediately before cleaning.

![CleanBit confirmation sheet separating Trash items from permanent deletions before cleanup](/assets/screens/en-confirm.webp "CleanBit shows exactly how much moves to the Trash versus what is permanently deleted—nothing is removed until you confirm.")

**Pricing:** Unlimited Smart Scan, Space Analysis, Large Files, Duplicate detection, and App Uninstaller inspection—plus your **first 2 cleans**—are **free** on the Mac App Store. Continued unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 one-time lifetime purchase**.

> [!NOTE]
> **Honest Sandbox Boundaries — What CleanBit Cannot Clean:** Because CleanBit stays inside Apple's App Sandbox without root privileges, it **cannot and does not** delete APFS local Time Machine snapshots, pending macOS updates, `/System/Library/Caches`, `/Library/Caches`, `/private/tmp`, or iCloud Drive synced files (CleanBit warns you to use Finder's *Remove Download* instead). CleanBit is strictly a disk space cleaner—it does not claim to "free RAM," boost CPU speed, or run security-scanning checks.

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Related Guides & Tools

- Want to check exactly how much disk space is free vs. purgeable before cleaning? Read [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/).
- Need to track down oversized files, hidden multi-file folders, or exact duplicate copies? Read [How to Find Large Files on a Mac (and Delete Them Safely, 2026)](/guides/how-to-find-large-files-on-mac/) and [How to Find and Remove Duplicate Files on a Mac Safely (2026)](/guides/how-to-find-and-remove-duplicate-files-on-mac/).
- Still seeing huge gray **System Data**? Read [Mac "System Data" Is Huge: What It Is and How to Clear It Safely](/guides/mac-system-data-huge-how-to-clear/).
- Clearing temporary files, caches, or removing old apps? Read [How to Delete Temporary Files on Mac Safely (2026)](/guides/how-to-delete-temporary-files-on-mac/), [How to Clear Browser Cache on a Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/), [Is It Safe to Delete `~/Library/Caches` on a Mac?](/guides/is-it-safe-to-delete-library-caches-mac/), and [How to Uninstall Apps on a Mac Completely](/guides/how-to-uninstall-apps-on-mac-completely/).
- Comparing Mac cleaners and disk analyzers? See [Best Disk Cleaners on the Mac App Store (2026)](/guides/best-disk-cleaners-mac-app-store/), [Best CleanMyMac Alternatives for Mac (2026)](/guides/best-cleanmymac-alternatives-mac/), [Best Free Mac Cleaners (2026)](/guides/best-free-mac-cleaners/), [Best Mac Disk Space Analyzers & DaisyDisk Alternatives (2026)](/guides/best-mac-disk-space-analyzers-daisydisk-alternatives/), and [Best Developer Disk Cleaners for Mac (CLI & GUI)](/guides/best-developer-disk-cleaners-mac/).
- Prefer a zero-install command-line check? Try our read-only [Mac Disk Check Audit Generator](/tools/disk-check/).

## Frequently Asked Questions

### How much free disk space should I keep on a Mac?
Aim to keep at least **10–15% of your SSD free** (or **20–40 GB minimum** on a 256 GB MacBook). macOS needs spare headroom for virtual memory swap files, APFS snapshots, app updates, and major macOS upgrades—which often require 25–40+ GB of temporary space during installation.

### What is the fastest safe way to free up space on a Mac without deleting personal files?
Start with four low-risk targets that rarely hold personal documents: (1) empty the **Trash**, (2) delete old `.dmg`/`.pkg` installers in `~/Downloads`, (3) clear non-running third-party app and browser caches in `~/Library/Caches`, and (4) if you code, clear Xcode `DerivedData`, old `iOS DeviceSupport`, and rebuildable package manager caches (`npm`, `uv`, `Homebrew`).

### Why did my Mac storage not go down after I deleted large files?
Three common causes: (1) the files are still sitting in the **Trash**—empty the Trash to reclaim the blocks; (2) **APFS local Time Machine snapshots** are temporarily retaining the deleted blocks until a Time Machine backup runs or macOS automatically thins them; or (3) **System Settings → Storage** has not finished recalculating Spotlight metadata yet (wait a few minutes or restart).

### Is it safe to use a Mac cleaner app to free up disk space?
It depends on how transparent the tool is and what permissions it asks for. Be wary of apps that demand root passwords for routine home-folder cleanup or bundle opaque "System Junk" checkboxes without explaining what will be deleted. Sandboxed Mac App Store utilities like **CleanBit** run without root privileges, explain every item before you confirm, and send review items, build artifacts, and uninstalled apps to the Trash so you can put them back.

### Does freeing up disk space make a Mac faster?
Clearing caches does not "free RAM" or increase CPU clock speed on a healthy Mac—in fact, apps may open slightly slower once while rebuilding their caches. However, if your startup SSD is critically full (under ~10% free space), reclaiming space lets macOS create virtual memory swap files and install updates normally again, which resolves severe low-storage slowdowns and freezes.

### Can I free up disk space on a Mac without using Terminal?
Yes. You can reclaim most everyday storage entirely through **System Settings → General → Storage**, **Finder** (`Downloads`, `Shift + Command + G` → `~/Library/Caches`, `Command + F` large-file search, and iCloud Drive's *Remove Download*), or a visual Mac App Store utility like **CleanBit**—no Terminal commands required.
