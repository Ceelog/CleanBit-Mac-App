---
title: Clear Browser Cache on Mac Without Losing Logins (2026)
description: Clear Safari, Chrome, Arc, Brave, Edge, Vivaldi & Firefox cache on Mac without losing cookies or logins—plus hidden profile cache paths & real Mac sizes.
target_query: how to clear browser cache on mac
category: Mac Storage
date: 2026-12-18
updated: 2026-12-23
image: /assets/screens/en-smart-scan.webp
ai_disclosure: Written by the CleanBit developer with AI assistance. All browser cache paths and storage measurements come from a real developer Mac.
---

**To clear browser cache on a Mac without getting signed out of websites, use Safari's Develop → Empty Caches (`Option + Command + E`), check *only* "Cached images and files" in Chrome, Edge, Brave, Arc, or Vivaldi, or choose *only* "Temporary cached files and pages" in Firefox. If you use multiple browsers and want to check and clear all of them in one pass—without touching cookies, passwords, bookmarks, or history—you can also use a sandboxed Mac App Store cleaner like CleanBit ([Try CleanBit on the Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8) — unlimited free scan and first 2 cleans free).**

Most guides lump "cache" and "cookies" together, which is why people accidentally wipe their saved sessions, two-factor logins, and site preferences when they only wanted to reclaim SSD space or fix a broken webpage. This guide separates cache from login data across all seven major macOS browsers, gives you click-by-click steps that require zero Terminal knowledge, explains where Chromium and Firefox hide two separate cache layers on disk, and shows how to audit everything safely.

> [!TIP]
> **Want to see how much space your browsers and other caches are using before touching anything?** Build a 100% read-only Terminal command with our [Mac Disk Check tool](/tools/disk-check/), or inspect every cache visually with **[CleanBit on the Mac App Store →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**.

## Quick Reference: Clear Cache Without Deleting Cookies or Passwords

| Browser | Fastest Built-In Method (Keeps Logins) | What to Check / Click | Main Cache Locations on macOS |
|---|---|---|---|
| **Safari** | Enable Develop menu → **`Option + Command + E`** | **Develop → Empty Caches** (do *not* use Clear History) | `~/Library/Caches/com.apple.Safari` |
| **Google Chrome** | **`Shift + Command + Delete`** | Check **only** *Cached images and files* | `~/Library/Caches/Google/Chrome` + Profile `Cache` / `Code Cache` / `GPUCache` |
| **Arc** | **`Shift + Command + Delete`** (or `arc://settings/clearBrowserData`) | Check **only** *Cached images and files* | `~/Library/Application Support/Arc` (Profile `Cache` / `Code Cache` / GPU caches) |
| **Brave** | **`Shift + Command + Delete`** | Check **only** *Cached images and files* | `~/Library/Caches/BraveSoftware/Brave-Browser` + Profile caches |
| **Microsoft Edge** | **`Shift + Command + Delete`** | Check **only** *Cached images and files* | `~/Library/Caches/com.microsoft.edgemac` + Profile caches |
| **Vivaldi** | **`Shift + Command + Delete`** | Check **only** *Cached images and files* | `~/Library/Caches/com.vivaldi.Vivaldi` + Profile caches |
| **Firefox** | **Settings → Privacy & Security → Cookies and Site Data → Clear Data** | Check **only** *Temporary cached files and pages* | `~/Library/Caches/Firefox` + `~/Library/Application Support/Firefox/Profiles/*/cache2` |

## Cache vs. Cookies: Why Clearing Cache Doesn't Sign You Out

Before clicking anything, it helps to know what each browser bucket actually stores:

- **Browser Cache (safe to clear):** Saved copies of webpage images, stylesheets, JavaScript/WebAssembly bytecode (`Code Cache`), and GPU shader caches (`GPUCache`, `DawnCache`, `GrShaderCache`). Clearing cache frees disk space and forces stale web apps to reload fresh assets. On **one developer Mac** we measured with CleanBit's scan engine, **Chrome Disk Cache** alone held **5.06 GB across 8 items** (alongside **9.26 GB** of general App Caches out of **201.23 GB** discovered and **130.22 GB** safely cleanable).
- **Cookies & Site Data (skip to stay signed in):** Authentication tokens, login sessions, shopping carts, and per-site preferences (stored in separate profile databases such as `Cookies`, `Local Storage`, `IndexedDB`, and Safari Website Data).
- **History, Bookmarks & Passwords (never part of cache):** Stored in dedicated files (like Chromium `History`, `Bookmarks`, `Login Data`, Firefox `places.sqlite` / `logins.json`, or macOS Keychain / Passwords). Clearing only cache leaves all of these completely untouched.

> [!NOTE]
> **Realistic expectation:** Clearing browser cache reclaims disk space and fixes outdated webpage layouts—it does **not** boost Mac CPU speed or reclaim system memory. The first time you reopen frequently visited sites after clearing cache, pages may take a fraction of a second longer while static assets download again.

## Part 1: Step-by-Step Instructions for Each Mac Browser (No Terminal Needed)

### 1. How to Clear Safari Cache on a Mac (Without Deleting History or Cookies)

Using **Safari → Clear History** wipes your history, cookies, and logins all at once. To clear **only** Safari's cache while staying logged in everywhere, use Safari's built-in **Develop** menu:

1. Open **Safari**.
2. In the top menu bar, click **Safari → Settings…** (or press **`Command + ,`**).
3. Click the **Advanced** tab and check **Show features for web developers** at the bottom.
4. Close Settings—you will now see a **Develop** menu in the top menu bar.
5. Click **Develop → Empty Caches**, or press **`Option + Command + E`**.
6. Refresh your active tab (`Command + R`) if you were fixing a display issue.

Your browsing history, saved logins, cookies, tabs, and bookmarks remain intact.

*Want to clear data for just one stubborn website instead?* Go to **Safari → Settings → Privacy → Manage Website Data…**, search for that single domain, select it, and click **Remove**. (Note: removing a site's Website Data *will* sign you out of that specific site.)

### 2. How to Clear Google Chrome Cache on a Mac

Chrome stores cached files across every Chrome profile you use (Personal, Work, Client profiles). To clear cache without signing out:

1. Open **Google Chrome**.
2. Press **`Shift + Command + Delete`** (or click **Chrome → Delete Browsing Data…** from the menu bar).
3. Set **Time range** to **All time**.
4. **Uncheck** *Browsing history* and *Cookies and other site data*.
5. **Check only** **Cached images and files** (Chrome displays the approximate size right next to this line).
6. Click **Delete data**.

If you maintain multiple Chrome profiles, repeat those steps in each profile—or clear all profiles at once after quitting Chrome (see Parts 2 and 3 below).

### 3. How to Clear Arc, Brave, Microsoft Edge, and Vivaldi Cache on a Mac

Because **Arc**, **Brave**, **Microsoft Edge**, and **Vivaldi** are all built on Chromium, they share the same shortcut and cache-only safeguard:

1. Open the browser and press **`Shift + Command + Delete`** (in Arc, you can also press `Command + T` and type `Clear Browsing Data`).
2. Choose **All time** as the time range.
3. Uncheck **Browsing history**, **Download history**, and **Cookies and other site data**.
4. Leave **only** **Cached images and files** checked, then confirm.

### 4. How to Clear Firefox Cache on a Mac

Firefox separates cached web pages cleanly from cookies and saved logins:

1. Open **Firefox** and click **Firefox → Settings…** (`Command + ,`).
2. Select **Privacy & Security** in the left sidebar.
3. Scroll down to **Cookies and Site Data** and click **Clear Data…**.
4. **Uncheck** *Cookies and site data*.
5. **Check only** **Temporary cached files and pages** (Firefox shows how many MB or GB are cached).
6. Click **Clear**.

## Part 2: Why Browsers Often Keep Two Separate Cache Layers on macOS (Read-Only Audit)

If you cleared cache inside a browser and still suspect multi-profile caches or shader caches are eating gigabytes on your SSD, here is why: Chromium browsers and Firefox store caches in **two places** on macOS—not just `~/Library/Caches`:

1. **System-standard cache folder (`~/Library/Caches/...`):** Holds HTTP disk caches for Safari, Chrome, Edge, Brave, Vivaldi, and Firefox.
2. **Profile & GPU shader caches inside `~/Library/Application Support/...`:**
   - Chromium browsers (Chrome, Edge, Brave, Arc, Vivaldi) keep per-profile `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `GrShaderCache`, `GraphiteDawnCache`, plus top-level `ShaderCache` and `component_crx_cache` inside `~/Library/Application Support/<Browser>/`.
   - Firefox keeps per-profile `cache2` folders inside `~/Library/Application Support/Firefox/Profiles/*/cache2`.

You can check how much disk space every browser's cache folders currently occupy using this **100% read-only** Terminal command (it deletes nothing; `du` reports total directory size):

```bash
# 100% read-only audit of macOS browser cache locations
du -sh \
  ~/Library/Caches/com.apple.Safari \
  ~/Library/Caches/Google/Chrome \
  ~/Library/Caches/com.microsoft.edgemac \
  ~/Library/Caches/BraveSoftware/Brave-Browser \
  ~/Library/Caches/com.vivaldi.Vivaldi \
  ~/Library/Caches/Firefox \
  ~/Library/Application\ Support/Google/Chrome/*/Cache \
  ~/Library/Application\ Support/Google/Chrome/*/Code\ Cache \
  ~/Library/Application\ Support/Google/Chrome/*/GPUCache \
  ~/Library/Application\ Support/Arc/*/Cache \
  ~/Library/Application\ Support/Arc/*/Code\ Cache \
  ~/Library/Application\ Support/Firefox/Profiles/*/cache2 \
  2>/dev/null | sort -h
```

> [!WARNING]
> **Never delete an entire browser folder inside `~/Library/Application Support/`** (such as `~/Library/Application Support/Google/Chrome` or `~/Library/Application Support/Arc`). Those parent folders contain your **Bookmarks, History, Passwords, Extensions, Cookies, and local profiles**. If you clean manually in Finder, quit the browser first (`Command + Q`) and only clear the explicit cache folders (`~/Library/Caches/<Browser>` or the `Cache` / `Code Cache` / `GPUCache` / `cache2` subdirectories)—never the profile root.

## Part 3: How to Clear All 7 Browsers Safely in One Pass with CleanBit

If you bounce between Safari, Chrome (with multiple work/personal profiles), Arc, Brave, Edge, Vivaldi, or Firefox, checking every browser's settings menu—and remembering which profile subfolders are safe—gets tedious fast.

I built **CleanBit** ([Mac App Store](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)) as a native macOS 15+ App Store utility that runs inside Apple's App Sandbox (no root privileges, no background helper daemon) and handles all seven browsers with explicit safety rules:

1. **Quit the browsers you want to clean (`Command + Q`)**: CleanBit checks currently running apps both during scanning and again right before deleting each item. Any browser that is still open is **automatically locked** so its cache cannot be removed while open handles exist.
2. **Run Smart Scan (free, unlimited)**: CleanBit scans both macOS `~/Library/Caches` entries and the safe Chromium/Firefox profile cache subdirectories (`Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `GrShaderCache`, `GraphiteDawnCache`, `ShaderCache`, `component_crx_cache`, and Firefox `cache2`)—and **never touches cookies, browsing history, bookmarks, passwords, extensions, or IndexedDB storage**.
3. **Review plain-language impact notes before confirming**: Every browser group tells you what it is and what happens when removed. Browser caches are grouped under **Recommended** (rebuilt automatically, deleted permanently by default to free space immediately—or you can switch Recommended items to move to the Trash in Settings). You can also clean just the **Browsers** group on its own without touching other categories.
4. **Confirm to clean**: The first 2 cleans are free; unlimited cleaning is available via monthly ($4.99), yearly ($19.99), or one-time lifetime purchase ($29.99).

![CleanBit Smart Scan showing Browser Caches and App Caches with clear impact descriptions](/assets/screens/en-smart-scan.webp "CleanBit separates browser caches from cookies and logins, explains every item before confirmation, and locks running browsers automatically.")

### Honest Sandbox Boundaries to Know

- **Safari cache requires optional Full Disk Access:** macOS protects `~/Library/Caches/com.apple.Safari` from standard sandboxed apps. Without granting optional Full Disk Access in System Settings, CleanBit will flag Safari Cache as needing permission—you can either grant optional Full Disk Access or clear Safari directly in 2 seconds with **`Option + Command + E`**.
- **Chrome, Edge, Brave, Arc, Vivaldi, and Firefox work with standard Home folder access** once you grant your Home folder in CleanBit's open panel.
- **No cookie/history wiping or system root claims:** CleanBit focuses on reclaiming disk space safely; it does not wipe privacy histories, "free RAM," or touch SIP-protected system caches (`/System/Library/Caches`).

### Still Low on Disk Space After Clearing Browser Caches?

Browser caches usually account for 1–8 GB on a typical Mac. If your SSD is still critically tight, the real culprit is often one of these larger categories:

- [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](/guides/how-to-check-storage-on-mac/) — see exact Available vs. Purgeable space and hidden folders
- [Is It Safe to Delete `~/Library/Caches` on a Mac?](/guides/is-it-safe-to-delete-library-caches-mac/) — safely audit third-party app and developer caches
- [How to Free Up Disk Space on Mac & MacBook (2026 Guide)](/guides/how-to-free-up-disk-space-on-mac/) — complete non-Terminal walkthrough
- [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](/guides/how-to-clear-package-manager-caches-mac/) — reclaim gigabytes from developer package caches
- [Mac "System Data" Is Huge: What It Is and How to Clear It Safely](/guides/mac-system-data-huge-how-to-clear/) — find out what really hides in System Data
- [How to Find Large Files on a Mac (and Delete Them Safely)](/guides/how-to-find-large-files-on-mac/) — locate multi-GB videos, DMGs, and archives
- [How to Find and Remove Duplicate Files on a Mac Safely](/guides/how-to-find-and-remove-duplicate-files-on-mac/) — remove exact duplicate downloads and photos
- [How to Uninstall Apps on a Mac Completely](/guides/how-to-uninstall-apps-on-mac-completely/) — clean up leftover `~/Library` files after removing apps
- [Best Disk Cleaners on the Mac App Store (2026)](/guides/best-disk-cleaners-mac-app-store/) — compare sandboxed, one-time-purchase options

## Frequently Asked Questions

### Will clearing browser cache on a Mac delete my passwords, bookmarks, or logins?
No—as long as you clear **only** the cache. In Safari, use **Develop → Empty Caches (`Option + Command + E`)** rather than *Clear History*. In Chrome, Arc, Brave, Edge, Vivaldi, and Firefox, uncheck *Cookies and site data*, *Browsing history*, and *Passwords*, and check only *Cached images and files* (or *Temporary cached files and pages* in Firefox).

### Why does clearing Safari History sign me out of websites?
Because Safari's **History → Clear History…** bundles browsing history, cookies, website data, and cached files into one action. If you only want to clear cached assets and keep your logins, enable **Safari → Settings → Advanced → Show features for web developers** and press **`Option + Command + E`** (**Develop → Empty Caches**).

### How much disk space does clearing browser cache actually free on a Mac?
It varies by how many browsers and profiles you use. Everyday browsing typically accumulates **500 MB to 5+ GB** across HTTP caches, JavaScript `Code Cache`, and GPU shader caches—on one developer Mac we measured, Chrome Disk Cache alone held **5.06 GB**. If you need tens of gigabytes back, check `Downloads`, large files, uninstalled app leftovers, or developer folders like Xcode `DerivedData` and `node_modules`.

### Should I quit Chrome or Safari before deleting cache folders manually?
Yes. Always press **`Command + Q`** to quit a browser completely before deleting files inside `~/Library/Caches` or browser profile cache folders. Deleting cache files while the browser holds open file handles can cause tab crashes or prevent macOS from reclaiming the freed disk blocks until the browser exits.

### Does clearing browser cache make my Mac faster?
Not in general. Browser caches exist to keep frequently used images and scripts on disk so pages load faster. Clearing cache frees SSD space and fixes stale webpage scripts or broken layouts, and it can help if your startup disk is critically full—but the first visit to each site afterward may load slightly slower while the cache rebuilds.

### Can a sandboxed Mac App Store app clear Safari and Chrome caches?
Yes, with clear macOS permission boundaries. With standard Home folder access, a sandboxed app like CleanBit can scan and clear cache folders for Chrome, Edge, Brave, Arc, Vivaldi, and Firefox while skipping cookies, history, and passwords. Because macOS restricts `~/Library/Caches/com.apple.Safari` under privacy protections, reading or cleaning Safari's cache requires optionally granting Full Disk Access—or you can clear Safari natively with `Option + Command + E`.
