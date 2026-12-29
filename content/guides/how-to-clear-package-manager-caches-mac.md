---
title: Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)
description: Clear npm, Homebrew, pip, uv, pnpm, Bun & Cargo caches on Mac safely (42+ GB measured on a dev Mac). Exact native CLI commands, _npx safety & sandboxed GUI.
target_query: npm cache clean
category: Developer Storage
date: 2026-12-21
updated: 2026-12-29
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All package manager cache sizes were measured on a real developer Mac.
---

**Yes—package manager download and build caches (`npm`, Homebrew, `pip`, `uv`, Yarn, Bun, SwiftPM, CocoaPods, Go, Cargo, and Gradle build caches) are safe to clear on a Mac when no installs or builds are running, and clearing them does not uninstall your existing libraries or break active projects.** Run each tool's native prune command (`npm cache clean --force`, `brew cleanup`, `pip cache purge`, `uv cache clean`, `pnpm store prune`) in Terminal, or inspect and clear 12+ developer caches in one pass—without touching config files or hard-linked `pnpm` stores—using a sandboxed Mac App Store cleaner like **CleanBit** ([Download CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).

> [!TIP]
> **Want to measure your Mac's developer caches before deleting a single byte?** Generate a 100% read-only Terminal audit command with our [Mac Disk Check script generator](/tools/disk-check/), or inspect every cache with plain-language impact notes in **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

Even if you already clean [old `node_modules` folders](/guides/how-to-find-and-delete-old-node-modules-on-mac/) and [Xcode `DerivedData`](/guides/is-xcode-deriveddata-safe-to-delete/), package managers quietly keep gigabytes of downloaded tarballs, wheels, bottles, and compiled artifacts inside `~/.cache`, `~/.npm`, and `~/Library/Caches`. On **one developer Mac we measured**, CleanBit's Smart Scan engine found **over 42 GB** across package manager caches alone—including **25.92 GB** in `uv` cache, **9.02 GB** in a `pnpm` store (listed as info-only), **5.74 GB** in `npm` cache, **854.9 MB** in `Bun` cache, **629.2 MB** in Swift Package Manager cache (**563 MB** cleanable), **406.2 MB** in Homebrew downloads, **284.3 MB** in `pip` cache, and **24.1 MB** in `pnpm` metadata cache (out of **211.32 GB** discovered and **163.4 GB** safely cleanable overall). Every Mac varies, so start with a read-only check.

## Quick Reference: macOS Package Manager Caches & Safe Commands

| Package Manager | Cache Location on macOS | Official Manual Command | What Happens After Clearing | CleanBit Coverage & Guard |
|---|---|---|---|---|
| **npm** | `~/.npm/_cacache`, `_logs`, `_prebuilds` | `npm cache clean --force` | Next `npm install` re-downloads tarballs; existing `node_modules` stay intact | **Recommended** (only `_cacache`/`_logs`/`_prebuilds`, skips configs; 10-min write guard) |
| **Yarn (Classic & Berry)** | `~/Library/Caches/Yarn`, `~/.yarn/berry/cache` | `yarn cache clean` | Re-downloads packages on next fresh install | **Recommended** (10-min recent-write guard) |
| **pnpm** | `~/Library/Caches/pnpm/metadata*` & `~/Library/pnpm/store` | `pnpm store prune` | Removes unreferenced packages from the hard-linked store safely | **Metadata: Recommended** · **Store: Info Only** (never deleted directly; prompts `pnpm store prune`) |
| **Bun** | `~/.bun/install/cache` | `bun pm cache rm` | Re-downloads packages on next `bun install` | **Recommended** (10-min recent-write guard) |
| **node-gyp** | `~/.cache/node-gyp` | `rm -rf ~/.cache/node-gyp` | Re-downloads Node headers next time a native addon compiles | **Recommended** |
| **uv (Python)** | `~/.cache/uv` | `uv cache clean` (or `uv cache prune`) | Re-downloads/rebuilds Python wheels on next `uv sync` | **Recommended** (30-min write guard; excludes `.lock` and `CACHEDIR.TAG`) |
| **pip (Python)** | `~/Library/Caches/pip` | `pip cache purge` | Re-downloads wheels on next `pip install`; existing `.venv` untouched | **Recommended** (10-min recent-write guard) |
| **Homebrew** | `~/Library/Caches/Homebrew/downloads` | `brew cleanup --prune=all` | Removes old formula/cask downloads and outdated versions; installed apps keep working | **Recommended** (`downloads` folder; 30-min recent-write guard) |
| **Swift Package Manager** | `~/Library/Caches/org.swift.swiftpm` | `swift package purge-cache` | Re-fetches Swift packages on next clean resolution | **Recommended** (blocked while Xcode is running + 10-min guard) |
| **CocoaPods** | `~/Library/Caches/CocoaPods` | `pod cache clean --all` | Re-downloads pods on next `pod install` | **Recommended** (10-min recent-write guard) |
| **Go** | `~/Library/Caches/go-build` | `go clean -cache` | Next `go build` recompiles packages (does not touch `~/go/pkg/mod`) | **Recommended** (`go-build` only; 10-min guard) |
| **Cargo (Rust)** | `~/.cargo/registry/cache` | `rm -rf ~/.cargo/registry/cache/*` | Re-downloads `.crate` archives when compiling a crate not already unpacked | **Recommended** (`.crate` archives only; 10-min guard) |
| **Gradle** | `~/.gradle/caches/build-cache-*` | Remove `build-cache-*` directories | Next Gradle build skips local build-cache hits; downloaded JAR dependencies (`modules-2`) stay intact | **Review** (moved to Trash; 30-min guard; skips `modules-2`) |

## Part 1: Run a 100% Read-Only Audit First

Before running any cleanup command, measure which package manager caches are actually large on your Mac. The command below is **100% read-only** (`du` reports total directory size, not necessarily what is safe to delete blindly):

```bash
# 100% read-only size audit of macOS package manager caches
du -sh \
  ~/.npm \
  ~/Library/Caches/Yarn \
  ~/.yarn/berry/cache \
  ~/Library/Caches/pnpm \
  ~/Library/pnpm/store \
  ~/.bun/install/cache \
  ~/.cache/node-gyp \
  ~/.cache/uv \
  ~/Library/Caches/pip \
  ~/Library/Caches/Homebrew \
  ~/Library/Caches/org.swift.swiftpm \
  ~/Library/Caches/CocoaPods \
  ~/Library/Caches/go-build \
  ~/.cargo/registry/cache \
  ~/.gradle/caches/build-cache-* \
  2>/dev/null | sort -h
```

On the developer Mac we measured, raw `du` showed **`~/.cache/uv` at 24.1 GB** (25.92 GB in decimal units reported by the scan engine), **`~/Library/pnpm/store` at 8.5 GB**, **`~/.npm` at 6.7 GB**, and **`~/Library/Caches/Homebrew` at 454 MB**—making Python `uv` and JavaScript caches far larger than Homebrew on an AI-heavy setup.

## Part 2: Step-by-Step Manual Cleanup Commands

Close active IDE builds, package installs, and Xcode before clearing caches so nothing is written mid-cleanup.

### 1. JavaScript & TypeScript (`npm`, Yarn, `pnpm`, Bun, `node-gyp`)

**npm:** Since npm v5, `npm cache clean` requires `--force` because npm verifies cache integrity automatically. It removes cached tarballs under `~/.npm/_cacache` without touching your installed projects or `~/.npmrc`:

```bash
# Check cache summary first, then clear
npm cache ls 2>/dev/null | wc -l
npm cache clean --force
```

> [!NOTE]
> Avoid deleting the entire `~/.npm` folder blindly—keep configuration files and active `_npx` tools intact. Targeting `_cacache`, `_logs`, and `_prebuilds` (or using `npm cache clean --force`) is much cleaner.

**Yarn (Classic & Berry):**

```bash
# Yarn Classic (v1) or Yarn Berry (v2+)
yarn cache clean
```

**pnpm (Important—Do Not `rm -rf` the Store Directly):**
Unlike `npm`, `pnpm` hard-links files from its global content-addressable store (`~/Library/pnpm/store`) into every project's `node_modules`. Deleting the store folder directly can break or orphan active projects. Always use `pnpm`'s own prune command, which deletes only packages no longer referenced by any project:

```bash
pnpm store prune
```

**Bun & `node-gyp`:**

```bash
bun pm cache rm
# Optional: remove cached Node C++ headers (re-downloaded if needed)
rm -rf ~/.cache/node-gyp
```

### 2. Python (`uv` and `pip`)

Modern Python workflows using **`uv`** (especially alongside AI agents and local scripts) often accumulate the largest single cache on a Mac—**25.92 GB** (`cleanbit-scan`) on the developer Mac we measured. `uv` offers two commands: `prune` (keeps wheels still referenced by active environments) and `clean` (clears the whole cache):

```bash
# Conservative: remove only unreachable entries
uv cache prune

# Full cache clear (safe when no uv commands are running)
uv cache clean
```

For classic **`pip`**:

```bash
# Inspect pip cache size first
pip cache info

# Clear downloaded wheel and HTTP caches
pip cache purge
```

Clearing `pip` or `uv` caches never removes packages already installed inside your project `.venv` directories.

### 3. macOS & Apple Ecosystems (Homebrew, SwiftPM, CocoaPods)

**Homebrew:** By default, Homebrew caches downloaded bottles and cask installers in `~/Library/Caches/Homebrew/downloads` and retains older formula versions until periodic cleanup runs. Preview what `brew cleanup` will remove with `-n` (dry run) first:

```bash
# Preview what Homebrew would remove (read-only)
brew cleanup -n --prune=all

# Remove outdated downloads and old formula versions
brew cleanup --prune=all

# Optional: remove unused dependency formulas
brew autoremove
```

**Swift Package Manager & CocoaPods:** Quit Xcode first so active package resolution isn't interrupted:

```bash
swift package purge-cache
pod cache clean --all
```

### 4. Go, Rust (`cargo`), and Gradle

**Go:** Go separates its **build cache** (`~/Library/Caches/go-build`, safe to clear anytime) from its **module download cache** (`~/go/pkg/mod`, slower to re-download). Start with the build cache:

```bash
# Clear compiled build cache only (fast, low friction)
go clean -cache

# Only if you also want to re-download Go module sources later:
# go clean -modcache
```

**Cargo (Rust):** Clearing `~/.cargo/registry/cache` removes compressed `.crate` archives while keeping unpacked crate sources (`~/.cargo/registry/src`) and installed binaries (`~/.cargo/bin`) intact. (To clean giant per-project `target/` folders, run `cargo clean` inside inactive repos instead.)

**Gradle:** Inside `~/.gradle/caches/`, `build-cache-*` holds reusable task outputs that can be removed safely, whereas `modules-2` stores downloaded library JARs that take much longer to fetch again. Move `build-cache-*` folders to the Trash rather than wiping all of `~/.gradle/caches/`.

## Part 3: What NOT to Delete Blindly

- **Do not `rm -rf ~/Library/pnpm/store`:** Use `pnpm store prune` so active hard-linked projects stay intact.
- **Do not wipe `~/.cache/uv/.lock` mid-install:** Wait until active `uv sync` / `uv pip` commands finish.
- **Do not wipe `~/.gradle/caches/modules-2` unless offline rebuild time doesn't matter:** Clearing only `build-cache-*` reclaims space with minimal re-download pain.
- **Do not confuse caches with project build folders:** Clearing package caches leaves project-level `node_modules`, `.venv`, `.build`, and `target/` directories untouched. If those are also taking tens of gigabytes, follow our guides on [deleting old `node_modules` safely](/guides/how-to-find-and-delete-old-node-modules-on-mac/) and [cleaning up Claude Code & Codex git worktrees](/guides/claude-code-worktrees-disk-space-mac/).
- **Expect one-time slower rebuilds:** Clearing caches frees disk space—it does not make macOS run faster or free RAM. Your next fresh install or clean build in each ecosystem will re-download what it needs.

## Part 4: Inspect and Clear All 12+ Package Caches in One Pass with CleanBit

I'm the developer of **CleanBit**, a native SwiftUI disk space cleaner distributed exclusively on the Mac App Store inside Apple's **App Sandbox** (macOS 15+, 9 languages, no root privileges, no background helper daemon). Instead of memorizing a dozen CLI flags across Node, Python, Apple, Rust, Go, and JVM toolchains, CleanBit scans them in one place with explicit safety guards:

1. **Smart Scan groups package manager caches by risk tier:**
   - **Recommended (rebuilds automatically):** `npm` (`_cacache`, `_logs`, `_prebuilds` only—natively protecting `~/.npm/_npx` so active `npx` CLI shims and MCP servers keep working), Yarn & Yarn Berry, `pnpm` metadata cache (skipping `pnpm/dlx*`), `Bun`, `node-gyp`, `pip`, `uv` (excluding `.lock` and `CACHEDIR.TAG`), Homebrew downloads, SwiftPM (blocked while Xcode is running), CocoaPods, Go build cache (`go-build`), and Cargo registry `.crate` archives (skipping `.cargo/registry/src` and `.cargo/git`). CleanBit's built-in protection policy also explicitly skips `pypoetry/virtualenvs*` and `ms-playwright*`, and every cache rule applies a **10- or 30-minute recent-modification guard** so caches touched by an active build or install are automatically locked.
   - **Review (never pre-selected; always moved to Trash):** Gradle `build-cache-*` (never touching `modules-2`), plus project build artifacts (`node_modules`, `.venv`, `.build`, `target`, `Pods`—automatically skipping Git-tracked files) and Xcode Archives.
   - **Info Only (visibility only; never deletable):** Hard-linked `pnpm` stores (`~/Library/pnpm/store`), Docker Desktop virtual disk images, and local AI model weights (Hugging Face, Ollama, LM Studio, PyTorch) are shown so you can see where gigabytes went without risking accidental deletion.
2. **Per-group cleaning & transparent confirmation:** In v1.0.2, you can clean just the Developer group inside Smart Scan, and the confirmation dialog separates what is deleted permanently (switchable to Trash in Settings) from what moves to the Trash.
3. **Honest sandbox limits:** Because CleanBit runs inside Apple's App Sandbox without root access, it cannot run `brew autoremove`, execute `pnpm store prune`, or inspect system-level directories outside your home folder like `/private/tmp` or APFS local snapshots.

![CleanBit Smart Scan showing developer package manager caches with impact explanations before confirmation](/assets/screens/en-smart-scan.webp "CleanBit Smart Scan surfaces uv, npm, Bun, SwiftPM, Homebrew, and pip caches alongside clear impact notes and safety tiers.")

**Pricing:** Unlimited Smart Scan, Build Artifacts, Space Analysis, Large Files, and Duplicate inspection—plus your **first 2 cleans**—are **free** on the Mac App Store. Optional paid plans are **$4.99/month**, **$19.99/year**, or **$29.99 lifetime** (one-time purchase; regional App Store prices may vary).

**[Download CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

For other high-impact Mac storage areas, see our guides on [finding and deleting old `node_modules` on a Mac](/guides/how-to-find-and-delete-old-node-modules-on-mac/), [whether Xcode `DerivedData` is safe to delete](/guides/is-xcode-deriveddata-safe-to-delete/), [deleting Xcode `iOS DeviceSupport` and `CoreSimulator` safely](/guides/ios-devicesupport-and-simulators-disk-space-mac/), [fixing huge Mac System Data storage](/guides/mac-system-data-huge-how-to-clear/), [deleting temporary files on Mac safely](/guides/how-to-delete-temporary-files-on-mac/), [clearing browser cache on a Mac without losing logins](/guides/how-to-clear-browser-cache-on-mac/), or our comparisons of [Best Mac Developer Disk Cleaners (2026): Xcode, Node & CLI](/guides/best-developer-disk-cleaners-mac/) and [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](/guides/best-disk-cleaners-mac-app-store/).

## Frequently Asked Questions

### Is `npm cache clean --force` safe to run on a Mac?
Yes. `npm cache clean --force` removes cached package tarballs inside `~/.npm/_cacache` and does not delete your project `node_modules`, `package.json`, global CLI tools, or `~/.npmrc`. The only trade-off is that your next `npm install` of a package not already in a project will download fresh tarballs from the registry.

### Does `brew cleanup` uninstall any of my apps or CLI tools?
No. `brew cleanup` deletes old downloaded installer archives in `~/Library/Caches/Homebrew/downloads` and previous versions of formulas you have already upgraded. Your current Homebrew formulas and GUI casks continue working normally.

### Why shouldn't I delete `~/Library/pnpm/store` manually?
`pnpm` saves disk space by hard-linking files from `~/Library/pnpm/store` into each project's `node_modules`. Running `pnpm store prune` safely removes only packages that no project on your Mac references anymore, whereas deleting the store directory directly can disrupt active projects or require reinstalling dependencies.

### Will running `uv cache clean` or `pip cache purge` break my Python virtual environments?
No. Both commands only remove cached wheel archives and HTTP download caches (`~/.cache/uv` and `~/Library/Caches/pip`). Packages already installed inside your `.venv` or Conda environments remain untouched.

### How much disk space can clearing package manager caches free on a Mac?
It depends on how many ecosystems you use. On one developer Mac we measured, package manager caches held over 42 GB in total—led by `uv` (25.92 GB), a `pnpm` store (9.02 GB, pruned via `pnpm store prune`), `npm` (5.74 GB), `Bun` (854.9 MB), SwiftPM (629.2 MB), Homebrew downloads (406.2 MB), and `pip` (284.3 MB). Run the read-only `du -sh` audit in Part 1 to check your own Mac first.
