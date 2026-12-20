---
title: Is Xcode DerivedData Safe to Delete? How to Clean It (2026)
description: Yes—Xcode DerivedData is safe to delete on Mac. See what's inside, when to quit Xcode, Finder and Terminal cleanup commands, and real Mac size data.
target_query: is deriveddata safe to delete
category: Developer Storage
date: 2026-11-21
updated: 2026-12-20
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All measurements were taken on a real developer Mac.
---

**Yes—Xcode's `DerivedData` folder is safe to delete after you quit Xcode.** None of your source code or Git history lives in `~/Library/Developer/Xcode/DerivedData`, and Xcode automatically rebuilds everything inside it the next time you open and compile a project—the only trade-off is a slower first build and index. You can remove it in Finder or Terminal below, or preview `DerivedData` alongside your other Xcode caches first with a sandboxed Mac App Store cleaner like **CleanBit** ([Try CleanBit free on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).

> [!TIP]
> **Want to measure all your Xcode folders read-only before deleting anything?** Generate a zero-install Terminal check with our [Mac Disk Check script generator](/tools/disk-check/), or run a free **Smart Scan** in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)** (caches are automatically locked if Xcode is still open).

On one developer Mac we measured, CleanBit's read-only scan engine found **34.55 GB** of safely cleanable `Xcode DerivedData` across 31 project folders (**32.2 GB** via `du`), while adjacent Xcode storage was even larger: **37.4 GB** (`du`) in `iOS DeviceSupport` (**40.21 GB** total / **25.9 GB** cleanable while keeping the 2 newest) and **66.4 GB** (`du`) in `CoreSimulator/Devices` (**41.53 GB** in simulator caches / **14.6 GB** cleanable from shut-down simulators). Your numbers will vary depending on how many projects and iOS SDKs you work with.

## What is inside `~/Library/Developer/Xcode/DerivedData`?

Whenever you open a project or workspace in Xcode, it creates a subfolder inside `DerivedData` containing:

- **Build intermediates and compiled binaries** (`Build/Intermediates.noindex`, `Build/Products`)
- **Code completion and navigation indexes** (`Index.noindex`)
- **Build and test logs** (`Logs`)
- **Resolved Swift Package checkouts** (`SourcePackages`) when using SwiftPM inside Xcode

None of your source code lives in `DerivedData`. It is purely generated build output and cache data.

## When should you quit Xcode before deleting it?

Always **quit Xcode first** before deleting `DerivedData`. Removing files while Xcode is actively indexing or compiling can cause failed builds or stale editor warnings until you restart Xcode.

Also keep in mind: if a project pulls Swift Packages from the internet, the next open after clearing `DerivedData` will re-fetch or re-resolve those packages, so avoid wiping it right before boarding a flight without Wi-Fi.

## How to check and delete `DerivedData` manually

### Check how much space Xcode folders occupy (read-only)

```bash
du -sh \
  ~/Library/Developer/Xcode/DerivedData \
  ~/Library/Developer/Xcode/iOS\ DeviceSupport \
  ~/Library/Developer/CoreSimulator/Devices \
  ~/Library/Developer/Xcode/Archives 2>/dev/null
```

### Option 1: Remove via Finder

1. Quit Xcode.
2. In Finder, press `Shift + Command + G`.
3. Paste `~/Library/Developer/Xcode/DerivedData` and press Return.
4. Select the project folders you no longer need (or everything inside `DerivedData`) and move them to the Trash, then empty the Trash.

### Option 2: Remove via Terminal

```bash
# Quit Xcode first, then clear the contents of DerivedData
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```

### Option 3: Check other Xcode folders carefully

| Folder | Safe to delete? | What happens |
|---|---|---|
| `DerivedData` | Yes (rebuilt automatically) | Next build & index takes longer |
| `iOS DeviceSupport` (older versions) | Usually yes | Xcode re-copies symbols if you reconnect an older iOS device |
| `CoreSimulator/Caches` | Yes (when simulators are shut down) | Simulator regenerates caches as needed |
| `Xcode/Archives` | **Review carefully** | Contains `.xcarchive` builds & dSYMs used to symbolicate App Store crash logs—do not delete blindly |

> [!NOTE]
> `DerivedData` is only one piece of developer storage. Before deleting `Archives`, make sure you no longer need the dSYM files for shipped app versions. For the even larger folders right next to `DerivedData`, see our guide on [deleting Xcode `iOS DeviceSupport` and `CoreSimulator` safely](/guides/ios-devicesupport-and-simulators-disk-space-mac/). You can also check [how to clear System Data on a Mac safely](/guides/mac-system-data-huge-how-to-clear/), [how to free up disk space on a Mac step by step](/guides/how-to-free-up-disk-space-on-mac/), [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/), [how to clear browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/), [where Claude Code, Cursor, and Codex store disk space](/guides/claude-code-cursor-codex-disk-space-mac/), [cleaning old `node_modules` folders](/guides/how-to-find-and-delete-old-node-modules-on-mac/), or our comparisons of [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/) and [Best Mac Developer Disk Cleaners (2026): Xcode, Node & CLI](/guides/best-developer-disk-cleaners-mac/).

## How CleanBit handles Xcode storage

I'm the developer of **CleanBit**, a sandboxed Mac App Store disk space cleaner for macOS 15+. CleanBit separates Xcode folders by risk instead of lumping them together (on the developer Mac we measured, Smart Scan discovered **180.02 GB** total and marked **108.71 GB** as safely cleanable in 10.5 seconds):

- **Recommended** (rebuilds automatically): `Xcode DerivedData` (**34.55 GB** on that Mac), old `iOS DeviceSupport` versions (automatically keeping the 2 newest), SwiftUI Preview Data, Xcode Build Products, and caches inside shut-down Simulator devices. Caches of apps that are currently running are blocked automatically.
- **Review** (not pre-selected, always moved to Trash): `Xcode Archives` (**2.5 GB** across 22 archives on that Mac), so you don't accidentally wipe shipped build archives and dSYMs.
- **Transparent confirmation & honest sandbox limits**: Before confirming, CleanBit splits how much will be permanently deleted vs. moved to the Trash—and you can switch Recommended caches to Trash in Settings if you prefer. Because CleanBit runs inside Apple's App Sandbox with no root access or background helper daemon, system-level Simulator runtime images under `/Library/Developer/CoreSimulator` remain manual via `xcrun simctl runtime delete` or Xcode Settings.

![CleanBit Smart Scan showing Xcode DerivedData, Old iOS DeviceSupport, and impact notes](/assets/screens/en-smart-scan.webp "CleanBit Smart Scan explains the impact of each Xcode cache before you confirm.")

**Pricing:** Unlimited Smart Scan, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store (v1.0.2, 9 languages, macOS 15+). Unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Frequently Asked Questions

### Will deleting `DerivedData` delete my source code or Git history?
No. Your source code and `.git` repository live in your project directory, not in `~/Library/Developer/Xcode/DerivedData`.

### How often should I clear Xcode `DerivedData`?
You don't need to clear it on a strict schedule. Clearing it once every few weeks—or whenever you finish a major project, upgrade Xcode, or see unexplained build glitches—is usually enough.

### Does deleting `DerivedData` break Swift Package Manager dependencies?
No, your package list is defined in `Package.swift` or your `.xcodeproj` and `Package.resolved`. Xcode will re-resolve and rebuild packages automatically the next time you open the project (an internet connection may be required if packages are not cached elsewhere).
