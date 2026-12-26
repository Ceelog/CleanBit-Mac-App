---
title: Delete Xcode iOS DeviceSupport & CoreSimulator Safely (2026)
description: Yes—old iOS DeviceSupport & CoreSimulator caches are safe to delete. Reclaim 30–50+ GB on Mac with exact xcrun simctl commands & real 2026 Mac sizes.
target_query: ios devicesupport delete
category: Developer Storage
date: 2026-11-22
updated: 2026-12-26
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All measurements were taken on a real developer Mac.
---

**Yes—older `iOS DeviceSupport` folders and unused Xcode `CoreSimulator` caches, unavailable devices, and old OS runtimes are safe to delete, and they often reclaim more Mac storage than `DerivedData`.** Every physical iOS version you debug leaves multi-gigabyte debug symbols behind, while Xcode upgrades accumulate old Simulator devices and system caches that macOS never prunes automatically—you can clean them manually with `xcrun simctl` below or inspect your home-folder Xcode caches visually first with a sandboxed Mac App Store cleaner like **CleanBit** ([Try CleanBit free on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).

> [!TIP]
> **Want to see how much space Xcode, `CoreSimulator`, and `iOS DeviceSupport` use before touching anything?** Generate a 100% read-only audit command with our [Mac Disk Check script generator](/tools/disk-check/), or run a free **Smart Scan** in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)** (the 2 newest DeviceSupport versions and active simulators are locked automatically).

On one developer Mac we measured (read-only `du`), **`~/Library/Developer/CoreSimulator/Devices` occupied 66.4 GB** and **`~/Library/Developer/Xcode/iOS DeviceSupport` occupied 37.4 GB**—together more than three times the **32.2 GB** sitting in `DerivedData` on the same machine. Keep in mind that `du` reports total folder size occupied, not how much is safe to delete blindly: active simulators hold your test app data, and deleting the DeviceSupport version matching your current test iPhone forces Xcode to re-copy symbols next time you plug it in.

## 1. Measure Xcode device and simulator storage first (read-only)

Before removing anything, inspect how much space each folder actually takes on your Mac:

```bash
du -sh \
  ~/Library/Developer/Xcode/iOS\ DeviceSupport \
  ~/Library/Developer/Xcode/watchOS\ DeviceSupport \
  ~/Library/Developer/Xcode/tvOS\ DeviceSupport \
  ~/Library/Developer/Xcode/visionOS\ DeviceSupport \
  ~/Library/Developer/CoreSimulator/Devices \
  ~/Library/Developer/CoreSimulator/Caches \
  ~/Library/Developer/Xcode/UserData/Previews 2>/dev/null
```

To see which installed Simulator runtimes (the multi-gigabyte OS disk images managed by Xcode) are eating space outside your home folder:

```bash
xcrun simctl runtime list
```

And to list your individual Simulator devices, including unavailable ones left over from older Xcode versions:

```bash
xcrun simctl list devices
```

## 2. What is CoreSimulator on Mac—and what is safe to remove?

**CoreSimulator** is Apple's background framework (`~/Library/Developer/CoreSimulator` plus system runtime images under `/Library/Developer/CoreSimulator`) that creates and runs virtual iPhone, iPad, Apple Watch, Apple TV, and Apple Vision Pro devices for Xcode. Each virtual device gets its own simulated filesystem, caches, and logs, while each installed iOS/watchOS/visionOS runtime disk image adds another 7–10 GB.

| Location | What lives inside | Safe to delete? | What happens after removal |
|---|---|---|---|
| `~/Library/Developer/Xcode/iOS DeviceSupport` (and `watchOS`, `tvOS`, `visionOS`) | Debug symbols copied from physical devices you connected to Xcode | **Older versions: yes** (keep your 1–2 newest OS versions) | Xcode re-copies symbols if you reconnect an older physical device |
| `~/Library/Developer/CoreSimulator/Caches` | Shared Simulator runtime and dyld caches | **Yes** (quit Simulator and Xcode first) | Simulator rebuilds caches on next launch |
| `~/Library/Developer/CoreSimulator/Devices/<UUID>/data/Library/Caches` (and diagnostic/asset caches) | Per-simulator system caches, MobileAsset downloads, and diagnostic logs | **Yes, when that simulator is shut down** | Installed test apps and app data stay intact; system assets re-download if needed |
| Entire `CoreSimulator/Devices/<UUID>` folders | Full virtual devices, including installed test apps, Keychain, and app data | **Review** (use `xcrun simctl`, not `rm -rf`) | Erases that simulator's apps and local test state permanently |
| Simulator Runtime Images (`/Library/Developer/CoreSimulator/Volumes` & Xcode Components) | Multi-GB iOS/watchOS/visionOS OS images (often 7–10 GB each) | **Older runtimes: yes** (via `xcrun simctl runtime delete` or Xcode Settings) | You must re-download that OS runtime if you need to test on it again |
| `~/Library/Developer/Xcode/UserData/Previews` | SwiftUI Canvas preview simulators and caches | **Yes** (quit Xcode first) | Xcode regenerates preview data next time you open a SwiftUI Canvas |

> [!NOTE]
> On Xcode 15 and newer, iOS 17+ devices use CoreDevice shared symbols rather than creating new folders inside `iOS DeviceSupport`. If your `~/Library/Developer/Xcode/iOS DeviceSupport` folder is still 20 GB+, those folders are almost always leftover symbols from iOS 16 and earlier test devices.

## 3. Safe manual cleanup commands

**Always quit Xcode and the Simulator app first** before deleting any Xcode or CoreSimulator files.

### Clean old `iOS DeviceSupport` versions

List folders sorted by modification date so you can see which OS versions you haven't touched in months:

```bash
ls -lt ~/Library/Developer/Xcode/iOS\ DeviceSupport
```

Keep the 1–2 newest versions you actively test on, and move older version folders to the Trash in Finder (`Shift + Command + G` → `~/Library/Developer/Xcode/iOS DeviceSupport`) or remove a specific old folder in Terminal:

```bash
# Example: remove one specific old iOS version folder after verifying its name
rm -rf ~/Library/Developer/Xcode/iOS\ DeviceSupport/16.4\ *
```

### Clean unavailable Simulator devices (safest first step)

When you update Xcode, simulators tied to removed runtimes become `unavailable` but stay on disk. Remove only unavailable devices with Apple's official CLI:

```bash
xcrun simctl delete unavailable
```

### Remove old Simulator runtimes (often the biggest win)

A single outdated iOS Simulator runtime can take **7–10 GB**. List installed runtimes with their identifiers:

```bash
xcrun simctl runtime list
```

Delete a specific unused runtime by its UUID (or remove them via **Xcode → Settings → Components**):

```bash
# Replace <RUNTIME_UUID> with the identifier from `xcrun simctl runtime list`
xcrun simctl runtime delete <RUNTIME_UUID>
```

You can also ask Xcode to preview or prune unused runtimes that haven't been used in over a set number of days:

```bash
# Preview runtimes unused for more than 90 days (read-only dry run)
xcrun simctl runtime delete --notUsedSinceDays 90 --dry-run

# Remove runtimes unused for more than 30 days
xcrun simctl runtime delete --notUsedSinceDays 30
```

### Clear SwiftUI Preview caches and shared Simulator caches

On Macs with active SwiftUI projects, `~/Library/Developer/Xcode/UserData/Previews` can quietly accumulate several gigabytes of preview simulators and caches. After quitting Xcode and Simulator:

```bash
xcrun simctl --set previews delete all
rm -rf ~/Library/Developer/CoreSimulator/Caches/*
```

> [!WARNING]
> Avoid running `rm -rf ~/Library/Developer/CoreSimulator/Devices/*` directly while `CoreSimulatorService` is running. Deleting device UUID folders behind `simctl`'s back can leave Xcode unable to boot simulators until you reboot or run `killall -9 com.apple.CoreSimulator.CoreSimulatorService`. Always use `xcrun simctl delete` to remove whole simulators.

For the rest of your Mac and developer storage footprint, check our guides on [whether Xcode `DerivedData` is safe to delete](/guides/is-xcode-deriveddata-safe-to-delete/), [how to clear System Data on a Mac safely](/guides/mac-system-data-huge-how-to-clear/), [how to free up disk space on a Mac step by step](/guides/how-to-free-up-disk-space-on-mac/), [whether `~/Library/Caches` is safe to delete](/guides/is-it-safe-to-delete-library-caches-mac/), [how to clear browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/), [finding and deleting old `node_modules` folders](/guides/how-to-find-and-delete-old-node-modules-on-mac/), and [cleaning Claude Code, Cursor, and Codex disk space](/guides/claude-code-cursor-codex-disk-space-mac/), or compare tools in [Best Mac Developer Disk Cleaners (2026)](/guides/best-developer-disk-cleaners-mac/) and [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/).

## 4. What CleanBit cleans—and what stays manual

I'm the developer of **CleanBit**, a sandboxed Mac App Store disk space cleaner for macOS 15+. CleanBit handles repetitive home-folder Xcode caches automatically with strict guards, while staying transparent about what requires `xcrun simctl` or Xcode Settings:

- **Old DeviceSupport Versions (Recommended)**: Scans `iOS`, `macOS`, `watchOS`, `tvOS`, `visionOS`, and `xrOS` DeviceSupport folders, blocks cleanup while Xcode is running, and **automatically keeps the 2 most recently modified versions** per platform. On one developer Mac we measured (180.02 GB discovered / 108.71 GB cleanable in 10.5 seconds), CleanBit found 6 `iOS DeviceSupport` folders (**40.21 GB**), locked the 2 newest, and marked **25.9 GB** as safely cleanable.
- **Caches Inside Simulator Devices (Recommended)**: Reads each simulator's `device.plist` and **only cleans simulators verified as shut down (`state == 1`)**, targeting only five regenerable cache/diagnostic paths (`Library/Caches`, `MobileAsset/AssetsV2`, `var/db/diagnostics`, `var/db/uuidtext`, and `PRBPosterExtensionDataStore`) so your installed simulator apps and test data remain untouched. On the same developer Mac, CleanBit found 45 simulator cache entries (**41.53 GB**), blocked 20 from non-shutdown simulators, and marked **14.6 GB** as safely cleanable.
- **Simulator Caches & SwiftUI Preview Data (Recommended)**: Cleans `CoreSimulator/Caches` and `Xcode/UserData/Previews` when Xcode and Simulator are closed, alongside `DerivedData` (**34.55 GB** cleanable on that machine) and `Xcode Archives` (**2.5 GB**, Review tier, always moved to Trash).
- **What CleanBit deliberately leaves to `xcrun simctl` / Xcode**: Because CleanBit runs inside Apple's App Sandbox without root access or a background helper daemon, it cannot delete system-level Simulator runtime disk images under `/Library/Developer/CoreSimulator`, and it does not delete entire Simulator devices (so it won't wipe your test app state). Use `xcrun simctl runtime delete` and `xcrun simctl delete unavailable` above for those.

![CleanBit Smart Scan showing Xcode DerivedData, Old iOS DeviceSupport, and Simulator caches with impact notes](/assets/screens/en-smart-scan.webp "CleanBit locks the 2 newest DeviceSupport versions and active simulators automatically, explaining the impact before you confirm.")

**Pricing:** Unlimited Smart Scan, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store (v1.0.2, 9 languages, macOS 15+). Unlimited cleaning is optional at **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Frequently Asked Questions

### Is it safe to delete `~/Library/Developer/Xcode/iOS DeviceSupport`?
Yes, especially older iOS versions you no longer debug on physical devices. Deleting a version only removes cached debug symbols for that OS build; if you plug in a device running that version later, Xcode copies the symbols again. Keeping the 1–2 most recent versions avoids waiting on your daily test device.

### Does deleting Simulator caches remove my installed test apps or Core Data / UserDefaults?
Not if you only clear cache paths (`Library/Caches`, diagnostic logs, and `CoreSimulator/Caches`) on shut-down simulators. Running `xcrun simctl erase` or `xcrun simctl delete`, however, wipes the entire simulated device including installed apps and local app data.

### Why did deleting `CoreSimulator/Devices` not free the 15 GB of iOS runtimes I saw in Storage Settings?
Simulator **devices** (in `~/Library/Developer/CoreSimulator/Devices`) store per-device data and caches, whereas Simulator **runtimes** (the OS images themselves) are managed separately in `/Library/Developer/CoreSimulator` and Xcode Components. Run `xcrun simctl runtime list` and `xcrun simctl runtime delete <UUID>` (or open **Xcode → Settings → Components**) to reclaim runtime disk images.

### Can a sandboxed Mac App Store cleaner delete Xcode Simulator runtimes?
No. Simulator runtime disk images live in system-managed locations outside your user home folder, which Apple's App Sandbox cannot modify. A sandboxed cleaner like CleanBit can safely clean `DerivedData`, old `DeviceSupport` folders, SwiftUI Preview data, and caches inside shut-down simulator devices in your home folder, while runtime images should be removed with `xcrun simctl runtime delete` or Xcode Settings.
