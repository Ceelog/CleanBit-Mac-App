---
title: How to Find Large Files on Mac & Delete Safely (2026)
description: Find large files and hidden ~/Library folders on Mac using System Settings, Finder (Command+F), read-only Terminal commands, or visual Space Analysis.
target_query: find large files on mac
category: Mac Storage
date: 2026-12-16
updated: 2026-12-23
image: /assets/screens/en-space.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All storage measurements were taken on a real developer Mac.
---

**To find large files on a Mac quickly, open System Settings → General → Storage → Documents → Large Files for a built-in list, or press `Command + F` in Finder and filter by `File Size is greater than 100 MB` (add `System files → are included` to reveal hidden `~/Library` files).** Because single-file searches miss giant folders made of thousands of small files—like `node_modules` or Xcode `DerivedData`—combine file search with Finder's folder size view, a read-only `du` scan, or a visual Mac App Store space analyzer like **CleanBit** ([Try CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free) where manual removals always move to the Trash.

When your Mac SSD fills up, the hardest part is rarely deleting files—it is figuring out *where* 100+ GB disappeared without guessing or deleting something an app still needs.

> [!TIP]
> **Want to inspect your Mac's biggest folders before touching a single file?** Generate a zero-install, 100% read-only Terminal command with our [Mac Disk Check tool](/tools/disk-check/), or explore your storage visually with **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## 4 Ways to Find Large Files on a Mac (Comparison)

Each built-in method has a blind spot. Use this table to pick the fastest option for what you are trying to uncover:

| Method | Finds Single Large Files | Finds Giant Multi-File Folders (`node_modules`, Caches) | Shows Hidden `~/Library` & Dotfiles | Filters by Last Opened Date | Requires Terminal / Root |
|---|---|---|---|---|---|
| **System Settings → Storage → Documents** | Yes (visible personal files) | No | No | Yes (Last Accessed) | No |
| **Finder Search (`Command + F`)** | Yes (any size threshold) | No | Only if you add `System files → are included` | Yes (add Last Opened Date) | No |
| **Finder List View (`Calculate all sizes`)** | Yes | Yes (folder by folder) | Only inside `~/Library` via `Shift + Command + G` | Visible in columns | No |
| **Terminal (`find` + `du`)** | Yes (`find -size +500M`) | Yes (`du -sh`) | Yes | Possible with flags | Terminal (no root needed for `~`) |
| **CleanBit (Space Analysis & Large Files)** | Yes (Large Files filter) | Yes (interactive folder tree) | Yes (user-authorized folders; FDA optional for Safari/Trash) | Yes | No (Mac App Store sandboxed) |

## Why "Large Files" Searches Miss 100+ GB on Real Macs

On **one developer Mac** we measured (read-only CleanBit scan engine plus separate `du` directory totals—note that `du` shows total folder size, not what should be blindly deleted), almost none of the biggest storage hogs were single movie files on the Desktop:

- **CleanBit read-only Smart Scan engine (201.23 GB discovered, 130.22 GB recommended to clean in 11.6 seconds):**
  - **Xcode & iOS Simulators:** **47.94 GB** in Simulator device caches (**22 GB** cleanable across shut-down devices), **47.41 GB** in `Old iOS DeviceSupport` (**33.19 GB** cleanable while keeping the 2 newest), **35.66 GB** in `Xcode DerivedData`, and **2.66 GB** in `Xcode Archives` (Review)
  - **Everyday caches & browsers:** **9.26 GB** across 79 user `App Caches` (`~/Library/Caches`) and **5.06 GB** of Chrome Disk Cache
  - **Package managers & AI tools:** **17.46 GB** in `uv` cache, **4.7 GB** in `npm` cache, **829.1 MB** in Bun cache, **406.2 MB** in Homebrew downloads, **1.03 GB** in old Claude Code versions (**667 MB** cleanable), plus **19.05 GB** in Hugging Face models and **8.32 GB** in `pnpm` store (both **Info Only**, never deleted automatically)
- **Separate `du` directory totals on the same Mac:** **68.8 GB** spread across **318 `node_modules` folders**, **73.8 GB** in `CoreSimulator/Devices`, **44.2 GB** in `iOS DeviceSupport`, **33.2 GB** in `Xcode DerivedData`, **17.7 GB** in `~/.cache/huggingface`, **16.3 GB** in `uv` cache, **7.9 GB** in `pnpm` store, **5.4 GB** in `~/.npm`, **5.3 GB** across 10 `.venv` folders, **6.6 GB** in VS Code `Application Support`, **5.0 GB** in `~/.codex`, **2.5 GB** across 8 `.build` folders, and **1.5 GB** in `~/.claude`.

Notice the two blind spots this exposes:

1. **Hidden folders:** Default Finder and Storage views skip `~/Library` and hidden dotfiles (`~/.cache`, `~/.npm`, `~/.claude`, `~/.codex`).
2. **Multi-file giants:** Those **68.8 GB** of `node_modules` consist of hundreds of thousands of tiny files—so searching for "files larger than 500 MB" returns **zero** of them.

To reclaim serious space, you need both a **large-file search** and a **folder-size breakdown**.

## Part 1: Find Large Files Without Terminal (3 Built-In Mac Methods)

If you use your Mac for work, study, photography, video editing, or everyday browsing, start with these three graphical steps—no Terminal commands required.

### Method 1: Use System Settings → Storage → Large Files

This is the fastest safe starting point for personal files, old installers, and media attachments:

1. Click the **Apple menu () → System Settings → General → Storage** and wait a minute for macOS to finish sizing categories.
2. Click the info (`i`) button next to **Documents**, then select the **Large Files** tab to see your biggest personal files sorted by size and last-accessed date.
3. Also check the **Downloads** tab right beside it—forgotten `.dmg`, `.pkg`, `.iso`, and `.zip` installers frequently sit there for months.
4. Click the info (`i`) button next to **Messages** and **Mail** to sort huge video attachments and remove ones you no longer need.
5. Select any file you no longer need and click **Delete** (or click **Show in Finder** first to confirm what it is before moving it to the Trash).

### Method 2: Find Large Files Anywhere with Finder Search (`Command + F`)

Finder's search bar is far more flexible than System Settings—and with one extra filter, it can also reveal oversized files hidden inside `~/Library`:

1. Open **Finder** and navigate to your Home folder (`Shift + Command + H`).
2. Press **`Command + F`** to open Search, then click your Home folder name (not "This Mac") in the **Search:** bar so you stay inside your own user files.
3. Click the first filter dropdown (usually `Kind`), choose **Other…**, search for **File Size**, check its box, and click **OK**.
4. Set the filter to **File Size → is greater than → 100 MB** (or **500 MB** for a shorter list).
5. **Pro tip — add two more useful filters** by clicking the **`+`** button on the right:
   - Choose **Other… → System files → are included** so Spotlight shows oversized files inside `~/Library` (such as forgotten disk images, caches, or VM images).
   - Choose **Last opened date → is before** (e.g., 6 months ago) to surface forgotten exports, screen recordings, and installers you have not touched in months.
6. Switch to List view (`Command + 2`) and click the **Size** column header to put the largest files at the top. Always press **`Command + Delete`** to move files to the Trash first rather than deleting permanently.

### Method 3: Spot Giant Folders Made of Small Files in Finder

Because single-file search misses folders full of small files, switch Finder into folder-sizing mode:

1. Open **Finder**, press **`Shift + Command + H`** (Home folder), and switch to List view (`Command + 2`).
2. Press **`Command + J`** (Show View Options) and check **Calculate all sizes**.
3. Give macOS 10–30 seconds to calculate totals, then click the **Size** column header.
4. Expand the largest folders (such as `Downloads`, `Movies`, `Desktop`, or your coding workspace) using the disclosure arrows to drill straight into what is bloated.
5. To inspect your user Library the same way, press **`Shift + Command + G`**, type `~/Library`, press **Return**, and turn on **Calculate all sizes** (`Command + J`). Look especially at `~/Library/Caches`, `~/Library/Application Support`, and `~/Library/Developer`.

## Part 2: Read-Only Terminal Audit (For Developers & Power Users)

If you want exact byte totals in seconds—including hidden dotfiles (`~/.cache`, `~/.npm`, `~/.ollama`) that Finder skips by default—run these **100% read-only** commands in Terminal. They never modify or delete files:

```bash
# 1. Find the 25 largest individual files (> 500 MB) in your home folder (read-only)
find ~ -type f -size +500M -exec ls -lh {} + 2>/dev/null | sort -k5 -hr | head -n 25

# 2. Top 20 largest top-level folders in Home and ~/Library (read-only)
du -sh ~/* ~/Library/* 2>/dev/null | sort -hr | head -n 20

# 3. Check hidden dot-directories and local AI model caches (read-only)
du -sh ~/.cache/* ~/.npm ~/.claude ~/.codex ~/.ollama/models ~/.lmstudio/models 2>/dev/null | sort -hr

# 4. Check Docker disk usage via Docker's own CLI (read-only)
docker system df 2>/dev/null
```

Once you identify a huge folder:

- **Old `node_modules` or Git worktrees:** Follow [How to Find and Delete Old `node_modules` Folders on a Mac](/guides/how-to-find-and-delete-old-node-modules-on-mac/) and [Claude Code Worktrees Filling Your Disk?](/guides/claude-code-worktrees-disk-space-mac/).
- **Xcode `DerivedData`, `iOS DeviceSupport`, or Simulators:** Follow [Is Xcode DerivedData Safe to Delete?](/guides/is-xcode-deriveddata-safe-to-delete/) and [iOS DeviceSupport and Simulators Taking 40 GB?](/guides/ios-devicesupport-and-simulators-disk-space-mac/).
- **AI coding tools (Claude Code, Cursor, Codex):** Follow [Claude Code, Cursor and Codex Eating Disk Space on Your Mac?](/guides/claude-code-cursor-codex-disk-space-mac/).
- **Local AI models (`~/.cache/huggingface`, Ollama, LM Studio):** Remove models through `ollama rm <model>` or inside LM Studio rather than deleting partial shards blindly, and only remove weights you are willing to re-download later.

## Large Files You Should NOT Delete Blindly

Seeing a 20 GB or 60 GB file does not automatically mean it is junk. Stop and check before removing these five categories:

- **Synced iCloud Drive files:** Deleting a large file inside iCloud Drive via Trash deletes it from iCloud and every synced Apple device. Always right-click in Finder and choose **Remove Download** instead.
- **`~/Library/Containers` & `~/Library/Group Containers`:** Active apps (including Mail, Messages, WhatsApp, and sandboxed Mac App Store apps) store real user databases here. Only inspect leftover containers for apps you have already uninstalled.
- **`.photoslibrary` & iPhone/iPad backups (`~/Library/Application Support/MobileSync/Backup`):** Move your Photos library to an external SSD or delete old device backups through Finder/System Settings rather than deleting internal files inside a package.
- **Docker virtual disk (`Docker.raw`) & VM images:** Never `rm` `Docker.raw` while Docker Desktop is running—use `docker system prune` or reclaim space inside Docker Desktop's Settings.
- **`/System`, `/Library/Caches`, `/private/var/vm`, and APFS snapshots:** These belong to macOS. Never run `sudo rm -rf` on system folders or try to force-delete APFS local snapshots manually—see our guide on [Mac "System Data" Is Huge](/guides/mac-system-data-huge-how-to-clear/).

## Part 3: Find Large Files & Hidden Folders Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI disk cleaner distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—no root password, no background helper daemon, and Full Disk Access strictly optional.

Instead of switching between Finder filters and Terminal `du` scripts, CleanBit combines folder-level visualization, large-file filtering, and safe Trash recovery in one interface:

![CleanBit Space Analysis tree view drilling down into oversized folders on a Mac](/assets/screens/en-space.webp "CleanBit Space Analysis maps folder sizes level by level so multi-file giants like DerivedData and node_modules stand out immediately.")

1. **Drill down in Space Analysis:** Explore your authorized folders in a visual tree view to spot both single giant files and multi-file folders (`node_modules`, Xcode `DerivedData`, `iOS DeviceSupport`, forgotten archives) in seconds.
2. **Filter forgotten Large Files & Duplicates:** Open **Large Files** to sort and filter by **file size** and **last-opened date**, or run **Duplicates** to find byte-identical copies (CleanBit always keeps at least one copy). Every file you remove manually from Large Files, Space Analysis, or Duplicates **moves to the Trash** so you can right-click → **Put Back** anytime.
3. **Clear rebuildable caches with Smart Scan:** Smart Scan separates results into **Recommended** (safe rebuildable caches with running apps locked), **Review** (never pre-selected; always moved to the Trash—old `.dmg`/`.pkg` installers, uninstalled app leftovers, Git-safe `node_modules`/`.venv`/`.build`/`target`, date-filtered Claude Code & Codex sessions), and **Info Only** (Hugging Face, Ollama, LM Studio, PyTorch models, `pnpm` store, and Docker disk images—shown for visibility, never deleted).
4. **Verify everything on the Confirmation Sheet:** Before anything moves, CleanBit splits exactly what goes to the **Trash** versus what is **permanently deleted**, and re-checks paths, running-app locks, and cloud-sync status right before removing an item.

![CleanBit confirmation sheet separating Trash items from permanent deletions before cleanup](/assets/screens/en-confirm.webp "CleanBit splits Trash items and permanent deletions clearly—nothing is removed until you confirm.")

**Pricing:** Unlimited Space Analysis, Large Files inspection, Duplicate search, Smart Scan, and App Uninstaller scanning—plus your **first 2 cleans**—are **free** on the Mac App Store. Continued unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 one-time lifetime purchase**.

> [!NOTE]
> **Honest Sandbox Boundaries — What CleanBit Cannot Access or Delete:** Because CleanBit runs inside Apple's App Sandbox without root privileges, it only reads folders you explicitly authorize (Full Disk Access is optional and needed only if you want to include Trash, Safari cache, or other app containers). It **cannot** delete APFS local Time Machine snapshots, pending macOS updates, `/System/Library/Caches`, `/Library/Caches`, `/private/tmp`, or iCloud Drive synced files (it prompts you to use Finder's *Remove Download*). CleanBit does not claim to "free RAM" or "speed up Mac."

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Related Guides & Tools

- Want a complete Mac storage check or cleanup checklist too? Read [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/), [How to Free Up Disk Space on a Mac Safely (Step-by-Step Guide, 2026)](/guides/how-to-free-up-disk-space-on-mac/), and [How to Find and Remove Duplicate Files on a Mac Safely (2026)](/guides/how-to-find-and-remove-duplicate-files-on-mac/).
- Comparing visual Mac disk analyzers? See [Best Mac Disk Space Analyzers & DaisyDisk Alternatives (2026)](/guides/best-mac-disk-space-analyzers-daisydisk-alternatives/).
- Dealing with huge gray **System Data**, caches, package caches, or app leftovers? Read [Mac "System Data" Is Huge: What It Is and How to Clear It Safely](/guides/mac-system-data-huge-how-to-clear/), [Clear Browser Cache on Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/), [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/), [Is It Safe to Delete `~/Library/Caches` on a Mac?](/guides/is-it-safe-to-delete-library-caches-mac/), and [Uninstall Apps on Mac Completely & Clear Leftovers (2026)](/guides/how-to-uninstall-apps-on-mac-completely/).
- Want a zero-install Terminal script instead? Try our read-only [Mac Disk Check Audit Generator](/tools/disk-check/).

## Frequently Asked Questions

### How do I find the largest files on my Mac without downloading an app?
Open **System Settings → General → Storage**, click the info (`i`) icon next to **Documents**, and select **Large Files**. For a deeper search across your whole Home folder—including hidden `~/Library` files—press **`Command + F`** in Finder, add the **File Size** filter (`is greater than 100 MB` or `500 MB`), and add **System files → are included**.

### Why doesn't Finder show all the large files taking up my Mac storage?
Two reasons: first, Finder hides `~/Library` and dot-folders (`~/.cache`, `~/.npm`, `~/.ollama`) unless you explicitly add the **System files → are included** filter; second, massive developer folders like `node_modules` or Xcode `DerivedData` are made of tens of thousands of tiny files, so a single-file size search skips them completely. Turn on **Calculate all sizes** (`Command + J`) in List view or run a folder-level Space Analysis to see them.

### What Terminal command finds the largest files on a Mac safely?
Run `find ~ -type f -size +500M -exec ls -lh {} + 2>/dev/null | sort -k5 -hr | head -n 25` to list the 25 biggest individual files over 500 MB in your Home folder, and `du -sh ~/* ~/Library/* 2>/dev/null | sort -hr | head -n 20` to list the biggest folders. Both commands are 100% read-only and do not delete anything.

### Why didn't my Mac free space increase after I deleted large files?
First, make sure you emptied the **Trash**—files sitting in the Trash still occupy full SSD space. Second, if you use Time Machine, **APFS local snapshots** may hold onto deleted blocks until your next backup or until macOS automatically purges them when space runs low. Third, **System Settings → Storage** can take a few minutes (or a restart) to recalculate.

### Is it safe to delete large files inside `~/Library`?
Not indiscriminately. Re-creatable caches inside `~/Library/Caches` (for apps that are currently quit) and `~/Library/Developer/Xcode/DerivedData` are generally safe to remove, whereas `~/Library/Application Support`, `~/Library/Containers`, and `~/Library/Group Containers` often hold real user databases, logins, and app documents. Always identify which app owns a folder and move items to the **Trash** first so you can restore them with **Put Back**.

### Can CleanBit find large files and hidden folders without root access?
Yes. CleanBit runs inside Apple's Mac App Store **App Sandbox** with no root password and no background helper daemon. You authorize your Home folder once through the standard macOS open panel, and CleanBit scans both oversized individual files (**Large Files**, filterable by size and last-opened date) and multi-file folder totals (**Space Analysis**)—always moving manual deletions to the Trash.
