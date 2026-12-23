---
title: Uninstall Apps on Mac Completely & Clear Leftovers (2026)
description: Dragging a Mac app to the Trash leaves gigabytes in ~/Library. Safe Finder steps, Bundle ID Terminal checks, and sandboxed uninstaller rules (no root).
target_query: how to uninstall apps on mac completely
category: Mac Storage
date: 2026-12-09
updated: 2026-12-23
alt_de: programme-auf-mac-komplett-deinstallieren
alt_ja: mac-uninstall-apps-completely
image: /assets/screens/en-uninstall.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All storage measurements were taken on a real developer Mac.
---

**Dragging an app from `/Applications` to the Trash only removes the `.app` bundle—it leaves behind caches, preferences, sandbox containers, logs, and `Application Support` data inside `~/Library` (and sometimes system-wide launch agents or daemons).** To uninstall a Mac app completely, quit the app first, run its official uninstaller if it came from a `.pkg` installer, move the `.app` bundle to the Trash, and review only the matching leftover folders in `~/Library`—or inspect all of them visually in a sandboxed Mac App Store utility like **CleanBit** ([Try CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free) so personal data stays unchecked by default and every removed item goes to the Trash.

Most everyday Mac apps leave only a few megabytes behind, so dragging to the Trash is harmless for small utilities. Where leftovers genuinely hurt your storage is with Electron apps, creative suites, IDEs, browsers, messaging clients, games, and AI coding tools—whose `~/Library/Application Support` or `~/Library/Caches` folders can quietly stay at **2–10+ GB** long after the `.app` is gone.

> [!TIP]
> **Want to inspect where your Mac storage went without deleting a single file?** Generate a zero-install, 100% read-only Terminal audit command with our [Mac Disk Check tool](/tools/disk-check/), or scan your apps and orphaned leftovers visually in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## Why Dragging a Mac App to the Trash Leaves Files Behind

macOS keeps an application's executable code separate from the files it creates while running. Deleting `/Applications/Example.app` removes the app bundle itself, while its supporting files remain spread across your user Library (`~/Library`)—and, for apps installed via `.pkg` installers, occasionally in the root `/Library` directory:

| Location | What Lives Here | Typical Risk When Removing | Can Sandboxed App Store Uninstallers Inspect It? |
|---|---|---|---|
| `~/Library/Caches/` | Rebuildable web assets, thumbnails, update downloads (e.g., `.ShipIt`) | **Low** (rebuilds if you reinstall; quit app first) | **Yes** |
| `~/Library/Logs/` | Diagnostic and crash logs | **Low** | **Yes** |
| `~/Library/Application Support/` | App databases, plugins, Electron caches, local workspaces, models | **Medium–High** (may hold local settings, profiles, or projects—verify before deleting) | **Yes** (inside user-authorized home folder) |
| `~/Library/Containers/` & `~/Library/Group Containers/` | Sandboxed app data and shared App Group data (`<TeamID>.<bundleID>`) | **Medium–High** (contains user data; shared groups may serve companion apps) | **Yes** (with optional Full Disk Access) |
| `~/Library/Preferences/` (& `ByHost/`) | `.plist` settings files | **Low–Medium** (resets preferences if you reinstall) | **Yes** |
| `~/Library/Saved Application State/` | Window positions and resume state (`.savedState`) | **Low** | **Yes** |
| `~/Library/HTTPStorages/`, `WebKit/`, `Cookies/` | App-specific web storage and session cookies | **Medium** (signs you out if you reinstall) | **Yes** |
| `~/Library/LaunchAgents/` & `~/Library/Application Scripts/` | Per-user login helpers and app scripts | **Medium** (verify exact bundle ID; do not touch active companions) | **Yes** |
| `/Library/LaunchDaemons/`, `/Library/Application Support/`, `/Library/Extensions/` | System-wide root helpers, VPNs, drivers, license services | **High** (requires administrator password or vendor uninstaller) | **No** (strictly outside Apple's App Sandbox) |

## Real Numbers from One Developer Mac

To illustrate how large app support folders and caches grow outside `/Applications`, here is what we measured on **one developer Mac** (read-only `du` folder totals plus CleanBit's read-only scan engine—note that `du` directory size shows total footprint, not what should be blindly deleted):

- **Single-app support & tool directories (`du` totals):** **6.6 GB** inside VS Code's `~/Library/Application Support` folder alone, **5.0 GB** in `~/.codex`, **1.5 GB** in `~/.claude`, and **983 MB** in `~/.local/share/claude` (plus **17.7 GB** in `~/.cache/huggingface` for local models).
- **CleanBit read-only Smart Scan engine:** Discovered **201.23 GB** across built-in rules and marked **130.22 GB** as safely cleanable in 11.6 seconds—including **9.26 GB** across 79 user `App Caches` (`~/Library/Caches`), **5.06 GB** of Chrome Disk Cache, **35.66 GB** of Xcode `DerivedData`, **47.41 GB** of `iOS DeviceSupport` (**33.19 GB** cleanable while keeping the 2 newest), and **47.94 GB** of Simulator device caches (**22 GB** cleanable).

Even on a non-developer Mac, leaving two or three old Electron apps, creative suites, or messaging clients behind in `~/Library/Application Support` and `~/Library/Caches` easily ties up 10–30 GB inside macOS's gray **System Data** bar.

## Part 1: How to Uninstall Apps Completely Without Terminal (Finder Steps)

If you prefer not to use Terminal, follow these four Finder steps in order. Nothing here requires administrator commands for standard drag-installed apps.

### Step 1: Quit the app completely (including menu bar helpers)

1. Press `Command + Q` while the app is focused, or right-click its Dock icon and choose **Quit**.
2. Check the **menu bar** at the top right for helper icons belonging to that app and quit them too.
3. If macOS says the app cannot be moved to the Trash because it is still open, open **Activity Monitor** (via Spotlight), search the app's name, select its process, and click the stop (`X`) button → **Quit**.

### Step 2: Check for a built-in vendor uninstaller first

Before dragging anything manually, check whether the app came with its own uninstaller—especially if you originally installed it with a `.pkg` installer that asked for your Mac password (such as Adobe Creative Cloud, Microsoft Office, Docker Desktop, VPN clients, audio/printer drivers, or endpoint security suites):

- Look inside **Finder → Applications** for a folder with the app's name containing an `Uninstall <App>` utility, or open the original `.dmg` installer image to see if it includes an uninstaller.
- Vendor uninstallers know how to cleanly unregister **root-level `/Library/LaunchDaemons` and System Extensions** that manual Trash drags and sandboxed utilities cannot touch.

### Step 3: Remove the `.app` bundle

- **For apps downloaded from the web:** Open **Finder → Applications**, select the `.app`, and press `Command + Delete` (or drag it to the **Trash**).
- **For Mac App Store apps:** Open **Launchpad**, click and hold any icon until apps jiggle, and click the `X` beside the app—or move it to the **Trash** from `/Applications` (macOS will ask for your password or Touch ID).
- **For Homebrew Cask installs (if applicable):** Run `brew uninstall --cask <app-name>` in Terminal so Homebrew stays in sync.

### Step 4: Inspect and remove matching leftovers in `~/Library` via Finder

1. Open **Finder**, press `Shift + Command + G` (Go to Folder), and paste `~/Library` (make sure you include the tilde `~`, which opens your personal Library rather than the system `/Library`).
2. Check these four folders first—they hold 90%+ of leftover disk usage:
   - `~/Library/Application Support`
   - `~/Library/Caches`
   - `~/Library/Containers`
   - `~/Library/Preferences`
3. Switch to List view (`Command + 2`), press `Command + J`, and enable **Calculate all sizes** so large leftover folders stand out immediately.
4. Select **only** files or folders whose name or reverse-domain bundle ID (such as `com.vendor.appname`) unambiguously matches the app you just removed, and press `Command + Delete` to move them to the **Trash**.

> [!WARNING]
> **What NOT to delete in `~/Library`:**
> - **Never delete `com.apple.*` folders** or macOS subsystem directories (`CloudKit`, `FontRegistry`, `Keychains`, `Mobile Documents`).
> - **Do not delete shared vendor folders** (such as `Adobe`, `Microsoft`, `Google`, `JetBrains`) if you still use other apps from that same vendor.
> - **Watch out for side-by-side channels** (e.g., Chrome + Chrome Canary, VS Code + VS Code Insiders, or a Beta build alongside Stable)—they can share data or match similar folder names.
> - **Move items to the Trash first, do not empty immediately.** Use your Mac normally for a day to confirm no other app is affected; if anything looks off, open Trash, right-click the item, and choose **Put Back**.

## Part 2: Read-Only Terminal Check for Exact Bundle IDs & Leftovers

If you are comfortable with Terminal and want to verify every matching file **before** touching anything, grab the app's exact `CFBundleIdentifier` before deleting the `.app` bundle—then run 100% read-only searches:

```bash
# 1. Read the app's exact bundle identifier BEFORE moving it to the Trash (read-only)
mdls -name kMDItemCFBundleIdentifier -raw "/Applications/Example.app" && echo ""

# 2. Search your user Library for matching folders/files (read-only, replace bundle ID)
find ~/Library -maxdepth 2 -iname "*com.vendor.example*" 2>/dev/null

# 3. Check if any user or system launch agents/daemons reference the app (read-only)
ls -la ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons 2>/dev/null | grep -i "example"
```

If step 3 shows an entry under `/Library/LaunchDaemons` (notice no `~`), that is a system-wide background daemon—use the vendor's official uninstaller (or `launchctl bootout` per the vendor's documentation) rather than blindly deleting the `.plist`.

For a broader read-only view of all oversized folders in your home directory, see our [Mac "System Data" Is Huge guide](/guides/mac-system-data-huge-how-to-clear/) or our guide on [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/).

## Part 3: Uninstalling Apps and Catching Leftovers Visually with CleanBit

I'm the developer of **CleanBit: Disk Space Cleaner** (v1.0.2, macOS 15+, 9 interface languages), a native SwiftUI disk cleaner distributed exclusively on the **Mac App Store** inside Apple's **App Sandbox**—no root password and no background helper daemon.

CleanBit handles both **fresh uninstalls** (via the **App Uninstaller** tab) and **orphaned leftovers** from apps you already dragged to the Trash weeks ago (via **Smart Scan**):

![CleanBit App Uninstaller showing app bundle, caches, and unchecked personal data before moving to Trash](/assets/screens/en-uninstall.webp "CleanBit App Uninstaller separates disposable caches from personal app data and moves every removed item to the Trash.")

1. **Inspect exact associated files:** Open **App Uninstaller** in CleanBit (you grant `/Applications` access via macOS's standard folder picker only when using this feature). Select an app to see its `.app` bundle alongside matching leftovers across 12 `~/Library` locations—`Caches`, `Logs`, `Application Support`, `Preferences` (including exact `ByHost` UUID plists), `Saved Application State`, `HTTPStorages`, `WebKit`, `Cookies`, `LaunchAgents`, `Application Scripts`, `Containers`, and `Group Containers`.
2. **Built-in guardrails against false matches and shared suites:** CleanBit matches strictly by exact reverse-DNS bundle ID, 10-character Team ID Group Containers, and exact full-name variants (excluding 50+ generic words like `code`, `sync`, `helper`, `cache`, `google`, or `adobe`). If another copy, companion sub-product, or Beta/Nightly/Canary channel of the same app family is still installed, CleanBit automatically protects shared data so removing one channel does not wipe another. In **v1.0.2**, uninstalled-app detection also ignores `.app`-named installer aliases and prevents a single unreadable or disconnected `.app` bundle from locking unrelated apps' leftovers.
3. **Personal data stays unchecked by default, and everything goes to Trash:** Disposable caches and logs are pre-selected, while **Preferences, Application Support, Containers, Group Containers, Saved State, Cookies, WebKit, and LaunchAgents remain unchecked by default** so you opt in intentionally. Every item removed through App Uninstaller—and every orphaned leftover rule in Smart Scan—**always moves to the Trash** (never permanently deleted, even if you enable permanent deletion for safe caches), so you can always use **Put Back**.
4. **Already deleted the app earlier?** Run **Smart Scan** and check the **Uninstalled App** rules (`Uninstalled App Data`, `Containers`, `Preferences`, `Network Storage`, and `Web Data`), which sit in the **Review** tier (never pre-selected) and move to the Trash only when you confirm.

**Pricing:** Unlimited Smart Scan, Space Analysis, Large Files, Duplicate detection, and App Uninstaller inspection—plus your **first 2 cleans**—are **free** on the Mac App Store. Continued unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 one-time lifetime purchase**.

> [!NOTE]
> **Honest Sandbox Boundaries — What CleanBit Does (and Does Not) Remove:**
> - **Apple built-in apps, Mac App Store apps (including wrapped iPhone/iPad apps), and CleanBit itself:** CleanBit protects their `.app` bundles from deletion. Remove Mac App Store `.app` bundles in Finder or Launchpad; CleanBit can still inspect and clean their caches and user-Library leftovers (grant optional **Full Disk Access** to inspect other apps' `~/Library/Containers`).
> - **Root-level system files (`/Library/LaunchDaemons`, `/Library/Extensions`, `/Library/Application Support`):** Because CleanBit runs inside Apple's App Sandbox without root privileges, it cannot remove system-wide daemons or kernel/system extensions. Always run the vendor's official uninstaller for apps that installed root-level services.

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Related Guides & Comparisons

- Need to check your Mac's overall storage breakdown or follow a full cleanup checklist? Read [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/) and [How to Free Up Disk Space on Mac & MacBook (2026 Guide)](/guides/how-to-free-up-disk-space-on-mac/).
- Comparing uninstallers and Mac cleaners across free, open-source, and Mac App Store options? Read [Best Free Mac Cleaners (2026)](/guides/best-free-mac-cleaners/) (covers **AppCleaner** and **Pearcleaner** alongside CleanBit), [Best Disk Cleaners on the Mac App Store (2026)](/guides/best-disk-cleaners-mac-app-store/), and [Best CleanMyMac Alternatives for Mac (2026)](/guides/best-cleanmymac-alternatives-mac/).
- Still seeing huge gray storage after removing old apps? Read [Mac "System Data" Is Huge: What It Is and How to Clear It Safely](/guides/mac-system-data-huge-how-to-clear/), [Clear Browser Cache on Mac Without Losing Logins (2026)](/guides/how-to-clear-browser-cache-on-mac/), and [Is It Safe to Delete `~/Library/Caches` on a Mac?](/guides/is-it-safe-to-delete-library-caches-mac/).
- Developer or AI coding Mac? Check [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/), [Best Developer Disk Cleaners for Mac (CLI & GUI)](/guides/best-developer-disk-cleaners-mac/), or generate a read-only audit script with the [Mac Disk Check tool](/tools/disk-check/).
- Deutsch / 日本語: [Programme auf dem Mac komplett deinstallieren (ohne Reste in `~/Library`)](/de/guides/programme-auf-mac-komplett-deinstallieren/) · [Mac・MacBook アプリの完全な消し方・アンインストール方法（`~/Library` 残りファイル対策）](/ja/guides/mac-uninstall-apps-completely/).

## Frequently Asked Questions

### Does dragging an app to the Trash completely uninstall it on a Mac?
No. Dragging `/Applications/AppName.app` to the Trash removes only the application bundle. Supporting files—such as `~/Library/Caches`, `~/Library/Application Support`, `~/Library/Containers`, `~/Library/Preferences`, logs, and login agents—remain on your Mac until you remove them manually, run the app's official uninstaller, or use an app uninstaller.

### Where are leftover app files stored on macOS?
For most user-installed apps, leftovers live inside your personal Library folder (`~/Library`): primarily `~/Library/Application Support`, `~/Library/Caches`, `~/Library/Containers`, `~/Library/Group Containers`, `~/Library/Preferences` (and `ByHost`), `~/Library/Saved Application State`, `~/Library/Logs`, `~/Library/HTTPStorages`, `~/Library/WebKit`, and `~/Library/LaunchAgents`. Apps installed via `.pkg` installers can also place system-wide helpers in `/Library/LaunchDaemons` or `/Library/Application Support`.

### Is it safe to delete folders inside `~/Library/Application Support`?
Only when you are certain the folder belongs exclusively to an app you have uninstalled and no longer need its local data, projects, or settings. Never delete folders belonging to apps you still use, Apple system folders (`com.apple.*`), or shared vendor directories (like `Adobe` or `Microsoft`) when sibling apps remain installed. Always move folders to the Trash first rather than deleting permanently so you can right-click → **Put Back** if needed.

### Why can't a sandboxed Mac App Store uninstaller delete system daemons or App Store app bundles?
Apple's App Sandbox intentionally prevents Mac App Store utilities from requesting root privileges or modifying protected `/Library` system directories, and apps like CleanBit also protect Mac App Store and Apple `.app` bundles from automated bundle deletion. For standard third-party apps, a sandboxed uninstaller can safely move the `.app` bundle and user-space `~/Library` leftovers to the Trash; for `.pkg` apps that installed root-level daemons or drivers, the vendor's official uninstaller is always the safest tool.

### How do I remove leftover files from an app I already deleted weeks ago?
You can inspect `~/Library/Application Support`, `~/Library/Caches`, `~/Library/Containers`, and `~/Library/Preferences` in Finder (`Shift + Command + G`, List view with **Calculate all sizes**) and move folders belonging to clearly uninstalled apps to the Trash—or run **CleanBit Smart Scan**, which flags orphaned `Uninstalled App` leftovers in the **Review** tier (unchecked by default, moved to Trash only after you confirm).

### Should I use a Mac App Store uninstaller or a free standalone tool like AppCleaner or Pearcleaner?
If you only want a free, single-purpose app uninstaller outside the Mac App Store, **AppCleaner** (freeware) and **Pearcleaner** (open source) are well-regarded choices—AppCleaner focuses strictly on drag-and-drop uninstalls, while Pearcleaner also finds orphaned files and Homebrew apps. If you prefer a **Mac App Store–sandboxed** app with no root helper that combines app uninstallation with everyday cache cleanup, visual space analysis, duplicate finding, and developer/AI coding cleanup in one tool (with 2 free cleans and a one-time lifetime option), **CleanBit** is built for that workflow.
