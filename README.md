# CleanBit: Disk Space Cleaner for macOS

**Free up Mac disk space and know exactly what you're removing.**

CleanBit is a native SwiftUI disk space cleaner built for macOS 15+ and distributed exclusively on the Mac App Store inside Apple's App Sandbox. Every item explains what it is and what happens if you remove it—and nothing is deleted until you confirm.

- **Website:** https://getcleanbit.app/
- **简体中文:** https://getcleanbit.app/zh/
- **Mac App Store:** https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=github-readme&mt=8
- **Video Demo (YouTube):** https://www.youtube.com/watch?v=SQDQhvJGRfY
- **Storage Guides:** https://getcleanbit.app/guides/

![CleanBit Smart Scan](assets/screens/en-smart-scan.webp)

## Key Highlights

- **Three Clear Safety Tiers:** Results are grouped into *Recommended* (caches that rebuild automatically), *Review* (not pre-selected; always moved to the Trash), and *Info Only* (shown for awareness; never deletable).
- **Transparent Confirmation:** Before deletion, CleanBit splits how much goes to the Trash vs. what is permanently deleted—and re-checks every item right before removing it.
- **Built for Developers & AI Coding:**
  - Xcode DerivedData, old iOS DeviceSupport versions, SwiftUI previews, and shut-down simulator caches
  - Package manager caches: npm, Yarn, pnpm, Bun, pip, uv, Swift Package Manager, CocoaPods, Homebrew, Go, Cargo, and Gradle
  - **Build Artifacts:** `node_modules`, `target`, `.build`, `.venv`, and `Pods` with last-modified dates; anything tracked by Git is skipped automatically
  - **AI Tools & Sessions:** Old Claude Code versions, Claude desktop caches, and date-filtered Claude Code / Codex sessions; local models (Hugging Face, Ollama, LM Studio) are listed as info-only
- **Space Analysis, Large Files, Duplicates & App Uninstaller:** Visual folder map, Spotlight-assisted large file search, byte-identical duplicate finder (always keeping at least one copy), and clean app removal.
- **Sandboxed & Honest:** Runs in macOS App Sandbox with no root privileges and no background helper daemon. File names, paths, and file contents never leave your Mac.
- **9 Interface Languages & Per-Group Cleaning (v1.0.2):** Supports English, Simplified Chinese, Traditional Chinese, Japanese, Korean, French, German, Spanish, and Russian (following macOS system language), plus per-group cleaning inside Smart Scan and safer uninstalled-app detection.

## Guides

Practical Mac storage guides with manual Terminal and Finder steps:

- [How to Check Storage on a Mac (GUI, Finder & Terminal, 2026)](https://getcleanbit.app/guides/how-to-check-storage-on-mac/)
- [Clear npm, Homebrew, pip & uv Caches on Mac Safely (2026)](https://getcleanbit.app/guides/how-to-clear-package-manager-caches-mac/)
- [How to Clear Browser Cache on a Mac (Safari, Chrome, Arc, Brave & Firefox) Without Losing Logins (2026)](https://getcleanbit.app/guides/how-to-clear-browser-cache-on-mac/)
- [How to Find and Remove Duplicate Files on a Mac Safely (2026)](https://getcleanbit.app/guides/how-to-find-and-remove-duplicate-files-on-mac/)
- [How to Find Large Files on a Mac (and Delete Them Safely, 2026)](https://getcleanbit.app/guides/how-to-find-large-files-on-mac/)
- [How to Free Up Disk Space on a Mac Safely (Step-by-Step Guide, 2026)](https://getcleanbit.app/guides/how-to-free-up-disk-space-on-mac/)
- [How to Uninstall Apps on a Mac Completely (and Remove Leftover Files Safely)](https://getcleanbit.app/guides/how-to-uninstall-apps-on-mac-completely/)
- [How to Clear System Data on Mac: Fix Huge Storage (2026)](https://getcleanbit.app/guides/mac-system-data-huge-how-to-clear/)
- [Best Mac Disk Space Analyzers & DaisyDisk Alternatives (2026): Visual Maps, Tree Views & Sandboxed Options](https://getcleanbit.app/guides/best-mac-disk-space-analyzers-daisydisk-alternatives/)
- [Best Free Mac Cleaners (2026): Built-In Tools, Open-Source Utilities & Free-to-Try App Store Options](https://getcleanbit.app/guides/best-free-mac-cleaners/)
- [Best CleanMyMac Alternatives for Mac (2026): Sandboxed, One-Time Purchase & Open-Source Options](https://getcleanbit.app/guides/best-cleanmymac-alternatives-mac/)
- [Best Mac Developer Disk Cleaners (2026): Xcode, Node & CLI](https://getcleanbit.app/guides/best-developer-disk-cleaners-mac/)
- [Best Mac Disk Cleaners (2026): 7 Sandboxed App Store Apps](https://getcleanbit.app/guides/best-disk-cleaners-mac-app-store/)
- [Clean Up Claude Code & Codex Git Worktrees on Mac (2026)](https://getcleanbit.app/guides/claude-code-worktrees-disk-space-mac/)
- [Is `~/Library/Caches` Safe to Delete on Mac? (2026 Guide)](https://getcleanbit.app/guides/is-it-safe-to-delete-library-caches-mac/)
- [Delete Xcode iOS DeviceSupport & CoreSimulator Safely (2026)](https://getcleanbit.app/guides/ios-devicesupport-and-simulators-disk-space-mac/)
- [Claude Code, Cursor & Codex Disk Space on Mac: Fix (2026)](https://getcleanbit.app/guides/claude-code-cursor-codex-disk-space-mac/)
- [How to Find & Delete Old `node_modules` on Mac Safely (2026)](https://getcleanbit.app/guides/how-to-find-and-delete-old-node-modules-on-mac/)
- [Is Xcode DerivedData Safe to Delete? How to Clean It (2026)](https://getcleanbit.app/guides/is-xcode-deriveddata-safe-to-delete/)
- [2026 年 Mac 磁盘清理工具怎么选：App Store 沙盒版、开源命令行和老牌软件对比](https://getcleanbit.app/zh/guides/best-mac-disk-cleaners-comparison/)
- [Mac 上怎么找出并安全清理旧的 `node_modules`？](https://getcleanbit.app/zh/guides/mac-delete-node-modules/)
- [Programme auf dem Mac komplett deinstallieren (ohne Reste in `~/Library`)](https://getcleanbit.app/de/guides/programme-auf-mac-komplett-deinstallieren/)
- [Mac Systemdaten bereinigen & Cache sicher leeren (2026)](https://getcleanbit.app/de/guides/mac-systemdaten-und-cache-sicher-loeschen/)
- [Beste Cleaner-App für Mac (2026): Mac App Store, App Sandbox & Einmalkauf im Vergleich](https://getcleanbit.app/de/guides/beste-cleaner-app-mac-app-store/)
- [Mac・MacBook アプリの完全な消し方・アンインストール方法（`~/Library` 残りファイル対策）](https://getcleanbit.app/ja/guides/mac-uninstall-apps-completely/)
- [Mac の「システムデータ」を減らす安全な方法：肥大化する原因と手動・アプリ手順（2026）](https://getcleanbit.app/ja/guides/mac-system-data-huge-how-to-clear/)
- [Mac クリーナーおすすめ比較（2026）：無料・買い切り・App Store サンドボックス版を検証](https://getcleanbit.app/ja/guides/best-mac-cleaner-apps-comparison/)
- [Mac のキャッシュ削除は安全？容量を減らす手順と開発用キャッシュの整理方法](https://getcleanbit.app/ja/guides/mac-cache-delete-safely/)

## Support & Legal

- [Support & Troubleshooting](https://getcleanbit.app/support/)
- [Privacy Policy](https://getcleanbit.app/privacy/)
- [Terms of Use](https://getcleanbit.app/terms/)

## Local Preview (Website Source)

This repository hosts the static source for CleanBit's official website and guides (zero external dependencies, Node.js 20+):

```bash
npm run build
npm run preview
```
