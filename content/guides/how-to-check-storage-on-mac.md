---
title: How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)
description: Check disk space on a Mac in System Settings, Finder, Disk Utility, and Terminal—decode Available vs Purgeable storage and inspect hidden folders safely.
target_query: how to check storage on mac
category: Mac Storage
date: 2026-12-22
updated: 2026-12-22
image: /assets/screens/en-space.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All disk usage figures were measured read-only on a real developer Mac.
---

**To check storage on a Mac in macOS Sequoia or newer, open the Apple menu () → System Settings → General → Storage and wait 1–2 minutes for macOS to calculate each category.** For an exact folder-by-folder breakdown—including hidden `~/Library` directories and why **Available** and **Purgeable** numbers disagree—use **Finder** (`Command + I` and `Calculate all sizes`), **Disk Utility**, or read-only **Terminal** commands (`df -h`, `du -sh`), or inspect your folders visually with a free read-only scan in **CleanBit** ([Download CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan, Space Analysis, and first 2 cleans free).

> [!TIP]
> **Want a 100% read-only Terminal storage audit without typing commands by hand?** Generate a copy-paste audit script with our [Mac Disk Check tool](/tools/disk-check/), or explore your folders visually inside Apple's App Sandbox with **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

Most people check Mac storage for one reason: the drive feels unexpectedly full and macOS's built-in color bar hides tens of gigabytes inside vague buckets like **System Data** or **Documents**. Below are the four safest ways to check disk space on a MacBook or desktop Mac—from zero-Terminal graphical steps to exact APFS and hidden-folder audits.

## Quick Comparison: 4 Ways to Check Disk Space on a Mac

| Method | Best For | Shows Hidden `~/Library` & Dotfiles? | Separates Purgeable / Snapshots? | Needs Admin / Root? |
|---|---|---|---|---|
| **System Settings → Storage** | Fast category overview, Messages/Mail attachments, large Documents | No (lumps most into *System Data*) | No (blends purgeable into *Available*) | No |
| **Finder (`⌘I`, `⌘/`, `⌘J`)** | Checking drive free space and sorting visible folders by size | Only after pressing `Shift + Command + .` | Shows Purgeable in `Get Info` (`⌘I`) | No |
| **Disk Utility & Terminal (`df`/`du`)** | Exact APFS volume math, `~/Library` audit, local Time Machine snapshots | Yes (`du -sh ~/Library/*`) | Yes (`diskutil apfs list`, `tmutil`) | No (for Home & APFS status) |
| **CleanBit (Mac App Store)** | Interactive folder tree (**Space Analysis**) + plain-language cache breakdown | Yes (all authorized Home folders & dev/AI caches) | Shows Home-folder System Data; notes APFS snapshots are macOS-managed | No (App Sandbox; FDA optional) |

## Part 1: How to Check Storage on a Mac Without Terminal (3 Built-In Ways)

### Method 1: System Settings → General → Storage (macOS 13–15+)

This is the quickest graphical starting point on modern MacBooks and desktop Macs:

1. Click the **Apple menu ()** in the top-left corner of your screen and choose **System Settings**.
2. In the left sidebar, click **General**, then click **Storage**. (On older macOS Monterey 12 and earlier, open **Apple menu → About This Mac → Storage** instead.)
3. **Wait 1–3 minutes** for the colored bar to finish calculating—especially the gray **System Data** section at the right end.
4. Click the **info (`i`)** button beside each category to inspect what is inside:
   - **Applications:** Sort installed apps by size or last accessed date.
   - **Documents:** Switch tabs between **Large Files**, **Downloads**, **Unsupported Apps**, and **File Browser**.
   - **Messages & Mail:** Surface large video clips and attachments quickly.
   - **Developer** (shown if Xcode is installed): Summarizes Xcode caches, Device Support, and project build data.

> [!NOTE]
> System Settings intentionally hides most contents inside `~/Library` and dot-folders (`~/.npm`, `~/.cache`, `~/.claude`, `~/.codex`) inside the gray **System Data** bar, so clicking `(i)` will not appear on System Data itself.

### Method 2: Finder (`Get Info`, Status Bar & `Calculate all sizes`)

Finder gives you both a quick drive summary and folder-level size sorting:

1. **Check total capacity, Available, and Purgeable space:** Select **Macintosh HD** on your Desktop (or press `Shift + Command + C` in Finder to open *Computer*), then press **`Command + I`** (*Get Info*). You will see **Capacity**, **Available** (with **purgeable** listed in parentheses), and **Used**.
2. **Keep free space visible in every Finder window:** Press **`Command + /`** (or choose **View → Show Status Bar**) to display remaining space at the bottom of every Finder window.
3. **See folder sizes inside your Home folder:** Press **`Shift + Command + H`** to open your Home folder, switch to List view (**`Command + 2`**), press **`Command + J`** (*Show View Options*), and check **Calculate all sizes**. Click the **Size** column header to sort largest folders to the top.
4. **Reveal hidden folders:** Press **`Shift + Command + .`** (period) in Finder to toggle hidden folders like `~/Library`, `~/.cache`, and `~/.npm` into view (press the same shortcut again to hide them).

### Method 3: Disk Utility (Exact APFS Volume & Snapshot Breakdown)

When Finder and System Settings seem to disagree about how much disk space is actually free, open **Disk Utility** (`Command + Space` → type *Disk Utility*):

1. Click **View → Show All Devices** (`Command + 2`) in the menu bar.
2. Select **Macintosh HD - Data** (the APFS volume holding your apps and files) under the internal SSD container.
3. Check the bar at the top—Disk Utility separates **Used**, **Other Volumes**, **Purgeable**, and true **Free** space, and lists any active **APFS Snapshots** underneath (choose **View → Show APFS Snapshots**).

## Part 2: Why Mac Storage Numbers Often Don't Add Up

If you just deleted 30 GB of videos and your Mac still says the disk is full, one of four macOS storage mechanics is usually responsible:

1. **Trash isn't emptied:** Moving files to the Trash does not release SSD blocks until you empty the Trash (`Shift + Command + Delete` in Finder).
2. **"Available" includes Purgeable space:** Finder and System Settings count **Purgeable** data (cached iCloud files, local Time Machine snapshots, and temporary system caches) as *Available*, while installers and command-line tools often look at strictly **Free** blocks.
3. **APFS local Time Machine snapshots:** Even without an external backup drive plugged in, macOS can hold hourly APFS snapshots for ~24 hours that retain blocks from recently deleted files until macOS automatically thins them.
4. **Hidden `~/Library` and developer/AI directories:** Browser caches, app leftovers, Xcode simulators, package manager caches (`uv`, `npm`, `pnpm`), and AI coding tool data live inside hidden directories that standard Finder browsing skips.

### Real Storage Breakdown from One Developer Mac

To illustrate how much disk space hides outside `Documents` and `Downloads`, here is a read-only audit from **one developer Mac** (926 GB startup SSD, 120 GB available, measured on 2026-12-22):

- **Raw directory footprint via read-only `du`** *(note: `du` measures total folder size, not what should be deleted blindly)*:
  - `CoreSimulator/Devices`: **73.8 GB**
  - Project `node_modules` (318 folders in Home, excluding `Library`): **68.8 GB**
  - `iOS DeviceSupport`: **44.2 GB**
  - `Xcode DerivedData`: **33.2 GB**
  - `~/.cache/huggingface` (local AI models): **17.7 GB**
  - `uv` cache: **16.3 GB** · `pnpm` store: **7.9 GB** · `~/.npm`: **5.4 GB** · Homebrew cache: **454 MB**
  - VS Code `Application Support`: **6.6 GB** · `.venv` (10 folders): **5.3 GB** · `~/.codex`: **5.0 GB** · `.build` (8 folders): **2.5 GB** · `~/.claude`: **1.5 GB**
- **Read-only CleanBit Smart Scan engine on the same Mac:** Discovered **201.23 GB** across built-in rules and flagged **130.22 GB** as safely cleanable in **11.6 seconds**—including **35.66 GB** in `Xcode DerivedData`, **33.19 GB** cleanable out of 47.41 GB in old `iOS DeviceSupport`, **22 GB** cleanable out of 47.94 GB in shut-down simulator caches, **17.46 GB** in `uv` cache, **9.26 GB** in everyday user `App Caches`, **5.06 GB** in Chrome Disk Cache, **4.7 GB** in `npm` cache, and **667 MB** cleanable in old Claude Code versions—while listing **19.05 GB** of Hugging Face models and **8.32 GB** of hard-linked `pnpm` store strictly as **Info Only** (never deleted).

Every Mac is different: even on a non-developer Mac, old `.dmg` installers, browser caches, Messages videos, uninstalled app leftovers, and forgotten exports commonly account for 20–60+ GB.

## Part 3: Read-Only Terminal Commands to Check Mac Disk Space

Every command below is **100% read-only**—none of them modify or delete files, and none require `sudo`:

```bash
# 1. Exact capacity, used, and free space on your macOS Data volume
df -h /System/Volumes/Data

# 2. APFS container breakdown (capacity in use, free space, snapshots)
diskutil apfs list

# 3. Largest top-level folders in your Home directory (including dotfiles)
du -sh ~/* ~/.[!.]* 2>/dev/null | sort -hr | head -n 15

# 4. Largest folders hidden inside ~/Library
du -sh ~/Library/* 2>/dev/null | sort -hr | head -n 15

# 5. Check APFS local Time Machine snapshots (no sudo needed)
tmutil listlocalsnapshots /
```

Want a tailored read-only command that also checks Xcode, package managers, `node_modules`, and AI tool folders? Generate one in seconds with our [Mac Disk Check read-only audit tool](/tools/disk-check/).

## Part 4: Check Your Mac Storage Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI utility distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—with no root password and no background helper daemon.

If you want to see both **where space went** and **what is actually safe to remove** without juggling Finder shortcuts and Terminal `du` flags:

![CleanBit Space Analysis tree view showing folder sizes across a Mac](/assets/screens/en-space.webp "CleanBit Space Analysis maps folder sizes level by level so oversized directories, caches, and project folders stand out immediately.")

1. **Drill down folder by folder in Space Analysis:** Inspect your authorized Home folders in a fast tree view so both giant individual files and multi-file folders (`~/Library`, `node_modules`, `DerivedData`, old archives) appear immediately.
2. **Understand every item in Smart Scan before deciding:** CleanBit groups discovered storage into **Recommended** (rebuildable app, browser, and developer caches—running apps automatically locked), **Review** (never pre-selected; always moved to the **Trash**—old `.dmg`/`.pkg` installers, uninstalled app leftovers, Git-safe project build folders, date-filtered Claude Code & Codex sessions), and **Info Only** (Hugging Face/Ollama/LM Studio/PyTorch models, `pnpm` store, Docker disk images—shown for visibility, never deleted). Nothing is deleted until you review the confirmation split and click confirm.
3. **Spot Large Files, Duplicates & Low-Space Warnings:** Filter **Large Files** by size and last-opened date, find byte-identical **Duplicates** (always keeping at least one copy), or enable optional **menu bar status and low-disk-space alerts** so storage never surprises you before a macOS update.

> [!NOTE]
> **Honest App Sandbox Boundaries:** CleanBit only reads folders you explicitly authorize through the macOS open panel; file names, paths, and file contents never leave your Mac (CleanBit collects anonymous usage counts such as rule IDs and cleaned MB via Firebase Analytics, not file details). Full Disk Access is optional and only needed to inspect Trash, Safari cache, and other app containers. CleanBit cannot delete APFS local snapshots, `/private/tmp`, or protected `/System` caches, and does not claim to free RAM or speed up a healthy Mac.

**Pricing:** Unlimited **Space Analysis**, **Smart Scan**, **Large Files**, **Duplicates**, and **App Uninstaller** inspection—plus your **first 2 cleans**—are **free** on the Mac App Store. Optional paid upgrades are **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase; regional App Store prices may vary).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Next Steps After Checking Your Storage

Once you know what is using disk space, jump directly to the safe cleanup guide for that bucket:

- General cleanup checklist: [How to Free Up Disk Space on a Mac Safely (Step-by-Step Guide, 2026)](/guides/how-to-free-up-disk-space-on-mac/)
- Huge gray System Data bar: [How to Clear System Data on Mac: Fix Huge Storage (2026)](/guides/mac-system-data-huge-how-to-clear/)
- Big files, duplicates, temporary files, caches & old apps: [How to Delete Temporary Files on Mac Safely (2026)](/guides/how-to-delete-temporary-files-on-mac/), [How to Find Large Files on a Mac](/guides/how-to-find-large-files-on-mac/), [How to Find and Remove Duplicate Files on a Mac](/guides/how-to-find-and-remove-duplicate-files-on-mac/), [How to Clear Browser Cache on a Mac Without Losing Logins](/guides/how-to-clear-browser-cache-on-mac/), and [How to Uninstall Apps on a Mac Completely](/guides/how-to-uninstall-apps-on-mac-completely/)
- Developer & AI coding storage: [Clear npm, Homebrew, pip & uv Caches on Mac Safely](/guides/how-to-clear-package-manager-caches-mac/), [Is Xcode DerivedData Safe to Delete?](/guides/is-xcode-deriveddata-safe-to-delete/), [Delete Xcode iOS DeviceSupport & CoreSimulator Safely](/guides/ios-devicesupport-and-simulators-disk-space-mac/), and [How to Find & Delete Old `node_modules` on Mac Safely](/guides/how-to-find-and-delete-old-node-modules-on-mac/)
- Comparing visual analyzers & cleaners: [Best Free Mac Cleaners (2026): 100% Free & Open Source](/guides/best-free-mac-cleaners/), [Best Mac Disk Space Analyzers & DaisyDisk Alternatives (2026)](/guides/best-mac-disk-space-analyzers-daisydisk-alternatives/), and [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/)

## Frequently Asked Questions

### How do I check storage on a MacBook in macOS Sequoia or newer?
Click the **Apple menu ()** in the top-left corner, open **System Settings → General → Storage**, and wait 1–2 minutes for the color-coded storage bar to finish calculating. Click the info (`i`) icon beside Applications, Documents, Messages, Mail, or Developer to inspect individual items.

### Why do Finder, System Settings, and Disk Utility show different free space on Mac?
Finder and System Settings report **Available** space, which combines truly empty blocks with **Purgeable** storage (iCloud Drive local copies, local Time Machine snapshots, and temporary caches macOS can reclaim on demand). **Disk Utility** and Terminal's `df -h` distinguish strictly free blocks from purgeable space, which is why the numbers can differ by tens of gigabytes.

### How can I see hidden folders like `~/Library` when checking Mac storage?
In Finder, open your Home folder (`Shift + Command + H`) and press **`Shift + Command + .`** (period) to show hidden directories such as `~/Library`, `~/.cache`, and `~/.npm`. Switch to List view (`Command + 2`), press `Command + J`, and enable **Calculate all sizes**—or run `du -sh ~/Library/* 2>/dev/null | sort -hr | head -n 15` in Terminal for an instant read-only summary.

### What is "Purgeable" storage on a Mac, and can I delete it manually?
Purgeable space is data macOS tracks as safe to reclaim automatically when free space gets low—such as local copies of files already synced to iCloud Drive, local APFS Time Machine snapshots, and Apple TV/Music caches. You should not delete system snapshot directories manually; instead, use Finder's *Remove Download* on unneeded iCloud Drive folders, finish any pending Time Machine backup, or let macOS reclaim purgeable space automatically.

### How can I check what is taking up space on my Mac without using Terminal?
Combine **System Settings → General → Storage** (for Documents, Applications, Messages, and Mail) with **Finder's Calculate all sizes** (`Command + 2`, then `Command + J`) and **Disk Utility** (to see Purgeable space and APFS snapshots). If you want a single visual breakdown that also inspects hidden `~/Library` caches and developer folders without root access, **CleanBit** offers unlimited free **Space Analysis** and **Smart Scan** on the Mac App Store.
