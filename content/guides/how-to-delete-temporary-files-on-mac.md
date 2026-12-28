---
title: How to Delete Temporary Files on Mac Safely (2026)
description: Delete temporary files on Mac safely: see which temp folders clear on reboot (/tmp, /var/folders), how to clear caches, logs & installers, plus real data.
target_query: delete temporary files mac
category: Mac Storage
date: 2026-12-28
updated: 2026-12-28
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All disk usage figures were measured read-only on a real developer Mac.
---

**To delete temporary files on a Mac safely, start by restarting your Mac to let macOS flush OS-managed temp folders (`/private/tmp` and `/private/var/folders`), then clear persistent user-space clutter—old installers in `~/Downloads`, non-running app caches in `~/Library/Caches`, old logs in `~/Library/Logs`, and browser disk caches—without touching `/System` or `/Library`.** You can do every step manually in Finder and Terminal below, or inspect every persistent cache and temp group visually inside Apple's App Sandbox before deleting with **CleanBit** ([Download CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).

> [!TIP]
> **Want to measure where temp files and caches actually live before deleting anything?** Generate a 100% read-only audit command with our [Mac Disk Check tool](/tools/disk-check/), or preview every cache and temp group with plain-language impact notes in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

Unlike Windows—where a single `%TEMP%` folder holds most temporary junk—macOS splits temporary files into two distinct groups: **transient OS temp directories** that macOS clears automatically on reboot, and **persistent user-space temporary files** (app caches, browser caches, logs, incomplete downloads, installers, and developer build artifacts) that quietly grow for months unless you clean them. Knowing which bucket is which prevents accidental breakage and saves hours of guesswork.

## Where Temporary Files Live on a Mac (and What to Do With Each)

| Temp File Location | What Lives Inside | Clears on Reboot? | Safe Action |
|---|---|---|---|
| `/private/tmp` (linked as `/tmp`) | Short-lived sockets, installer scratch files, active app temp data | **Yes** | **Restart your Mac** — do not run `rm -rf /tmp/*` while apps are running |
| `/private/var/folders` (`$TMPDIR`) | Per-user macOS transient caches, QuickLook scratch, active process temp files | **Mostly yes** | **Restart your Mac** — managed by macOS; never delete manually while logged in |
| `~/Library/Caches` | Third-party app HTTP/image caches, updater downloads, package caches | **No** | Quit running apps first, then delete verified third-party folders (skip `com.apple.*` & dev runtimes) |
| `~/Library/Logs` | App crash reports, diagnostic logs, update logs | **No** | Delete old third-party app log folders/files you no longer need for troubleshooting |
| Browser disk caches (`Safari`, `Chrome`, `Arc`, `Brave`, `Edge`, `Firefox`) | Cached web assets, media, and compiled scripts | **No** | Clear *Cached images and files* only so cookies, logins, and passwords stay intact |
| `~/Downloads` (`.dmg`, `.pkg`, `.iso`, `.xip`, `.crdownload`, `.download`) | Finished app installers and aborted partial downloads | **No** | Move unneeded installers and broken partial downloads to the Trash |
| Developer & AI build caches (`Xcode DerivedData`, `npm`, `uv`, `Homebrew`, `Bun`, old Claude Code versions) | Rebuildable build intermediates and downloaded archives | **No** | Use official CLI prune commands or a sandboxed cleaner (keep `.npm/_npx` and active runtimes) |

## Part 1: How to Delete Temporary Files on Mac Without Terminal (5 Safe Steps)

If you use your Mac for everyday work, school, design, or browsing, you do not need Terminal or administrator passwords to clear temporary files safely.

### Step 1: Restart Your Mac First (Safely Flushes `/tmp` and `/var/folders`)

Before opening a single folder, save your work and click **Apple menu () → Restart**.

- Restarting cleanly clears `/private/tmp`, releases stale open file handles, lets macOS prune `/private/var/folders` scratch data, and releases temporary virtual memory swap files.
- If your Mac has been running for weeks on sleep mode, a simple restart often reclaims several gigabytes immediately with zero risk of crashing a running app.

### Step 2: Remove Old Installers & Incomplete Downloads in `~/Downloads`

Once you install a Mac app from a `.dmg` or `.pkg` file, the installer itself is just a temporary wrapper that sits in `Downloads` forever. Aborted browser downloads (`.crdownload`, `.part`, `.download`) also stay behind.

1. Open **Finder** and press **`Option + Command + L`** to open **Downloads**.
2. Switch to **List view** (`Command + 2`) and sort by **Kind** or **Size**.
3. Select finished **Disk Images** (`.dmg`), **Installer Packages** (`.pkg`), `.iso`/`.xip` archives, and abandoned partial downloads.
4. Press **`Command + Delete`** to move them to the **Trash**.

### Step 3: Clear Non-Running Third-Party Caches in `~/Library/Caches`

1. **Quit your apps first** (`Command + Q`)—especially web browsers, chat apps, creative apps, and editors—so nothing holds open cache files.
2. In **Finder**, press **`Shift + Command + G`** (*Go to Folder*), type `~/Library/Caches`, and press **Return**.
3. Switch to List view (`Command + 2`), press **`Command + J`**, and check **Calculate all sizes** so the largest cache folders rise to the top.
4. Select **only specific third-party app cache folders** whose apps are closed. **Skip** `com.apple.*` folders, macOS subsystem folders (`FontRegistry`, `Spotlight`, `CloudKit`, `Finder`), password managers, cloud sync apps, IDE indexes, and tool runtimes like `pypoetry/virtualenvs` or `ms-playwright`.
5. Press **`Command + Delete`** to move selected folders to the **Trash**. **Never delete the parent `~/Library/Caches` folder itself.**

Want the full breakdown of what is safe versus risky inside `~/Library/Caches`? Read [Is `~/Library/Caches` Safe to Delete on Mac? (2026 Guide)](/guides/is-it-safe-to-delete-library-caches-mac/).

### Step 4: Clear Old App Logs in `~/Library/Logs` and Browser Disk Caches

- **Old user app logs:** Press **`Shift + Command + G`** in Finder, open `~/Library/Logs`, and move large, outdated third-party app log files to the Trash (keep recent logs if you are actively debugging a crash). Leave system-level `/Library/Logs` and `/var/log` to macOS.
- **Browser temporary files (without losing logins):**
  - **Safari:** Enable **Develop** menu in *Safari → Settings → Advanced*, then press **`Option + Command + E`** (*Empty Caches*).
  - **Chrome / Edge / Brave / Arc:** Open *Delete Browsing Data*, check **only** *Cached images and files* (leave *Cookies* and *Passwords* unchecked).
  - **Firefox:** Open *Settings → Privacy & Security → Cookies and Site Data → Clear Data*, and check **only** *Temporary cached files and pages*.
  - For all 7 browsers and multi-profile cache paths, see [Clear Browser Cache on Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/).

### Step 5: Empty the Trash to Reclaim Disk Blocks

Moving temporary files to the Trash keeps them reversible while you relaunch your apps and confirm everything works normally. Once verified, empty the Trash (`Shift + Command + Delete` in Finder) so macOS actually frees the SSD blocks.

## Part 2: Real Temporary & Cache Footprint Measured on One Developer Mac

How much storage do persistent temporary files and caches actually take in practice? On **one developer Mac** (926 GB startup SSD, 120 GB available, measured read-only on 2026-12-22), CleanBit's Smart Scan engine discovered **201.23 GB** across built-in rules and flagged **130.22 GB** as safely cleanable in **11.6 seconds**:

- **Everyday user-space temporary clutter:**
  - `App Caches` (`~/Library/Caches`): **9.26 GB** cleanable across 79 items
  - `Chrome Disk Cache`: **5.06 GB** cleanable across 8 items
  - `App Logs` (`~/Library/Logs`): **31.1 MB** found, **11.6 MB** cleanable across 498 items (184 active/protected items automatically skipped)
- **Developer & AI temporary/build caches on the same Mac:**
  - `Xcode DerivedData`: **35.66 GB** cleanable (32 items)
  - Old `iOS DeviceSupport` versions: **33.19 GB** cleanable out of 47.41 GB (2 active versions kept)
  - Shut-down iOS Simulator caches: **22 GB** cleanable out of 47.94 GB (25 items protected)
  - Package manager caches: **17.46 GB** in `uv`, **4.7 GB** in `npm`, **829.1 MB** in `Bun`, **563 MB** cleanable in Swift Package Manager, **406.2 MB** in Homebrew downloads, **284.1 MB** in `pip`
  - AI tool temporary leftovers: **667 MB** cleanable out of 1.03 GB in old Claude Code versions (active binary protected) + **57.5 MB** in Claude Desktop cache
- **Intentionally left untouched (Info Only / Protected):** **19.05 GB** of local Hugging Face models, **377.7 MB** of PyTorch model cache, and **8.32 GB** of hard-linked `pnpm` store (shown for awareness, never deleted), plus protected paths like `.npm/_npx` so globally invoked CLI tools do not break.

*(Note: Every Mac varies widely. On an everyday non-developer MacBook, total temporary clutter is usually much smaller—typically 5–25 GB across browser caches, app caches, old `.dmg` installers, and forgotten downloads.)*

## Part 3: Read-Only Terminal Check & Safe Developer Temp Cleanup

If you prefer checking temporary directories from Terminal first, every command in this first block is **100% read-only** and requires no `sudo`:

```bash
# Inspect user-space caches, logs, and Downloads (read-only)
du -sh ~/Library/Caches ~/Library/Logs ~/Downloads 2>/dev/null

# Check current user transient temp folder and /private/tmp size (read-only)
du -sh "$TMPDIR" /private/tmp 2>/dev/null

# Top 15 largest cache folders inside ~/Library/Caches (read-only)
du -sh ~/Library/Caches/* 2>/dev/null | sort -hr | head -n 15
```

If you develop on your Mac, use each tool's official cleanup command instead of wiping hidden directories by hand:

```bash
# Homebrew download cache
brew cleanup --prune=all

# Python pip & uv caches
pip cache purge
uv cache prune

# npm cache (leaves ~/.npm/_npx intact better than blind rm -rf ~/.npm)
npm cache clean --force
```

> [!WARNING]
> **Do not run `sudo rm -rf /private/tmp/*` or `rm -rf /private/var/folders/*` while macOS is running.** Active apps, login services, and macOS daemons store live sockets, locks, and in-progress files inside those folders. Deleting them live can freeze apps or force a hard reboot—simply **restarting your Mac** clears them safely.

Need a deeper breakdown of package manager caches? See [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/).

## Part 4: Clear Persistent Temporary Files Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI utility distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—no root password and no background helper daemon.

Instead of hunting through `~/Library/Caches`, `~/Library/Logs`, browser profiles, and `Downloads` folder by folder, CleanBit organizes persistent temporary clutter into clear safety tiers:

![CleanBit Smart Scan showing App Caches, Browser Caches, and developer caches with impact notes](/assets/screens/en-smart-scan.webp "CleanBit explains what each temporary file group is and what happens if you remove it, while locking running apps automatically.")

1. **Recommended (rebuildable temporary caches):** Covers third-party `App Caches`, `App Logs`, QuickLook thumbnails, incomplete downloads, 7 browser disk caches (without touching cookies, history, or passwords), and 12+ developer & AI caches—while automatically **locking running apps** and skipping `com.apple.*`, `.npm/_npx`, `pypoetry/virtualenvs`, and `ms-playwright`. In **v1.0.2**, you can clean individual groups one at a time.
2. **Review (never pre-selected; always moved to Trash):** Covers old `.dmg`/`.pkg`/`.iso`/`.xip` installers in `Downloads`, uninstalled app leftovers, Git-safe project build folders (`node_modules`, `target`, `.build`, `.venv`), and date-filtered Claude Code & Codex sessions—always sent to the **Trash** so you can put items back if needed.
3. **Transparent Confirmation before deletion:** CleanBit splits exactly how much moves to the **Trash** versus what is permanently removed (you can also set Recommended caches to move to Trash in Settings), and re-checks every path, running-app lock, and cloud-sync status right before removing anything.

![CleanBit confirmation sheet separating Trash items from permanent deletions](/assets/screens/en-confirm.webp "Every cleanup shows the exact split between Trash and permanent removal—nothing is deleted until you confirm.")

> [!NOTE]
> **Honest App Sandbox Boundaries:** Because CleanBit stays inside Apple's App Sandbox without root privileges, it **cannot and does not** delete `/private/tmp`, `/private/var/folders`, `/System/Library/Caches`, `/Library/Caches`, APFS local Time Machine snapshots, or iCloud Drive synced files—restarting your Mac handles `/tmp` and `/var/folders` cleanly. CleanBit only reads folders you authorize through the macOS open panel; file names, paths, and file contents never leave your Mac (anonymous usage counts such as rule IDs and cleaned MB are collected via Firebase Analytics). Full Disk Access is optional and only needed for Trash, Safari cache, and other app containers. CleanBit reclaims disk space—it does not claim to "free RAM" or speed up a healthy Mac.

**Pricing:** Unlimited **Smart Scan**, **Space Analysis**, **Large Files**, **Duplicates**, and **App Uninstaller** inspection—plus your **first 2 cleans**—are **free** on the Mac App Store. Optional unlimited cleaning is **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase; regional App Store prices may vary).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Related Mac Storage Guides & Tools

- Want to check where all your storage went first? Read [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/) or run our read-only [Mac Disk Check Audit Generator](/tools/disk-check/).
- Looking for a full cleanup checklist beyond temporary files? Read [How to Free Up Disk Space on Mac & MacBook (2026 Guide)](/guides/how-to-free-up-disk-space-on-mac/) and [How to Clear System Data on Mac: Fix Huge Storage (2026)](/guides/mac-system-data-huge-how-to-clear/).
- Targeting specific cache types? See [Is `~/Library/Caches` Safe to Delete on Mac?](/guides/is-it-safe-to-delete-library-caches-mac/), [Clear Browser Cache on Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/), and [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/).
- Comparing Mac cleaner tools? Read [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/), [Best Free Mac Cleaners (2026): 100% Free & Open Source](/guides/best-free-mac-cleaners/), and [Best CleanMyMac Alternatives (2026): Free & One-Time Apps](/guides/best-cleanmymac-alternatives-mac/).

## Frequently Asked Questions

### Where are temporary files stored on a Mac?
macOS stores short-lived system temporary files in `/private/tmp` (linked as `/tmp`) and per-user transient folders under `/private/var/folders` (`$TMPDIR`). Persistent temporary clutter that survives reboots lives inside your Home folder: `~/Library/Caches`, `~/Library/Logs`, browser profile cache folders, old `.dmg`/`.pkg` installers in `~/Downloads`, and developer build caches such as `~/Library/Developer/Xcode/DerivedData`.

### Is it safe to delete `/tmp` or `/private/var/folders` on a Mac manually?
No—you should not manually delete files inside `/private/tmp` or `/private/var/folders` while logged in. Running apps and macOS background services actively read and write locks, sockets, and scratch files there. Simply **restarting your Mac** lets macOS clear transient system temp files cleanly without risking app crashes.

### Does restarting a Mac delete temporary files?
Restarting a Mac clears transient OS temporary files in `/private/tmp`, releases swap files, and allows macOS to prune stale scratch data in `/private/var/folders`. However, restarting does **not** remove persistent user-space files like `~/Library/Caches`, browser disk caches, old `~/Downloads` installers, `~/Library/Logs`, or Xcode and package manager caches.

### Will deleting temporary files remove my personal documents, photos, or passwords?
Not if you stick to genuine temporary locations: restarting your Mac, removing verified `.dmg`/`.pkg` installers in `Downloads`, clearing non-running third-party folders in `~/Library/Caches`, and clearing *Cached images and files* in your browser leave Documents, Photos, Keychain passwords, cookies, and bookmarks intact.

### Does deleting temporary files make a Mac faster?
Clearing temporary files and caches reclaims **disk space**, not RAM or CPU speed—in fact, apps may open slightly slower once while rebuilding their caches. However, if your startup SSD is critically full (less than ~10% free), freeing space allows macOS to create virtual memory swap files and install updates normally again.
