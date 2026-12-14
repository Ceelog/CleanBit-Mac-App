---
title: Mac・MacBook アプリの完全な消し方・アンインストール方法（~/Library 残りファイル対策）
description: Mac・MacBookでアプリをゴミ箱に入れるだけでは~/Libraryにキャッシュや設定が残ります。Terminal不要のFinder4手順、確認コマンド、App Sandbox対応アプリでの安全な完全削除を解説。
target_query: mac アプリ 消し方
category: Mac ストレージ
date: 2026-12-14
updated: 2026-12-14
alt_slug: how-to-uninstall-apps-on-mac-completely
alt_en: how-to-uninstall-apps-on-mac-completely
alt_de: programme-auf-mac-komplett-deinstallieren
image: /assets/screens/en-uninstall.webp
ai_disclosure: CleanBit 開発者が AI 補助を用いて執筆し、1 台の開発用 Mac での実測データに基づいて作成しています。
---

**Mac・MacBook でアプリを「アプリケーション」フォルダからゴミ箱へドラッグするだけでは、`.app` 本体しか消えず、`~/Library` 内にキャッシュ・設定ファイル（`.plist`）・Application Support データ・サンドボックスコンテナ・ログなどの残りファイルが残ります（`.pkg` インストーラで入れたアプリは `/Library` に常駐デーモンが残ることもあります）。** アプリを安全に完全削除（アンインストール）するには、①アプリを完全終了、②公式アンインストーラの有無を確認、③`.app` 本体を削除、④Finder で `~/Library` の 4 大残留フォルダだけ確認してゴミ箱へ移すのが基本手順です。関連ファイルを画面上で一括確認したい場合は、Mac App Store 専売・App Sandbox 対応の **CleanBit**（[Mac App Store で CleanBit を試す](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)／スキャン無制限・初回 2 回クリーン無料）を使えば、個人データを初期未選択のまま保護しつつ削除対象をすべてゴミ箱へ移動できます。

小規模なユーティリティアプリであれば、ゴミ箱へ捨てるだけでも残るファイルは数 MB 程度で実害はほとんどありません。ストレージを圧迫しやすいのは、Electron 製アプリ、動画・デザイン編集ソフト、IDE、ブラウザ、チャットアプリ、ゲーム、AI コーディングツールなどです。これらは `.app` 本体を消した後も、`~/Library/Application Support` や `~/Library/Caches` に **2〜10 GB 以上** のデータが残ったままになることがあります。

> [!TIP]
> **1 ファイルも消さずに現在の容量内訳を確認する：** インストール不要・削除処理ゼロの読み取り専用コマンドを自動生成したい方は [Mac ディスクチェックツール](/tools/disk-check/) を使えます。アプリごとの関連ファイルや削除済みアプリの残留データを視覚的に確認したい方は **[Mac App Store で CleanBit を無料スキャン試用する →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Mac でアプリをゴミ箱に入れても残りファイルが消えない理由

macOS はアプリの実行ファイル本体（`/Applications/Example.app`）と、アプリが動作中に作成するキャッシュ・設定・データファイルを別の場所に分けて保存します。そのため `.app` 本体を削除しても、個人用ライブラリ（`~/Library`）やシステム全体の `/Library` に以下のようなファイルが残ります。

| 保存場所 | 主な中身 | 削除時のリスク | App Store サンドボックス版で確認可能？ |
|---|---|---|---|
| `~/Library/Caches/` | 再生成可能なキャッシュ、サムネイル、アップデート一時ファイル（`.ShipIt` 等） | **低**（再インストール時に自動再生成。先にアプリを終了） | **はい** |
| `~/Library/Logs/` | 診断ログ・クラッシュログ | **低** | **はい** |
| `~/Library/Application Support/` | アプリのデータベース、プラグイン、Electron キャッシュ、ローカル作業データやモデル | **中〜高**（ローカル設定・プロフィール・制作データを含む場合があるため要確認） | **はい**（許可したホームフォルダ内） |
| `~/Library/Containers/`・`Group Containers/` | サンドボックス対応アプリのデータ、関連アプリ間共有データ（`<TeamID>.<bundleID>`） | **中〜高**（ユーザーデータを含む。関連アプリが共有している場合あり） | **はい**（任意のフルディスクアクセス許可時） |
| `~/Library/Preferences/`（`ByHost/` 含む） | `.plist` 設定ファイル | **低〜中**（再インストール時に設定が初期化される） | **はい** |
| `~/Library/Saved Application State/` | ウィンドウ位置や前回の作業状態の復元データ（`.savedState`） | **低** | **はい** |
| `~/Library/HTTPStorages/`・`WebKit/`・`Cookies/` | アプリ固有の Web ストレージ・ログインセッション情報 | **中**（再インストール時に再ログインが必要） | **はい** |
| `~/Library/LaunchAgents/`・`Application Scripts/` | ユーザー単位のログイン時起動ヘルパー・スクリプト | **中**（正確な Bundle ID を確認し、稼働中の関連アプリは触らない） | **はい** |
| `/Library/LaunchDaemons/`・`/Library/Application Support/`・`/Library/Extensions/` | システム全体の root 権限ヘルパー、VPN、ドライバ、ライセンス管理サービス | **高**（管理者パスワードまたは公式アンインストーラが必要） | **いいえ**（Apple App Sandbox 外のため不可） |

## 1 台の開発用 Mac で実測したアプリ周辺データの占有サイズ

`/Applications` の外にあるアプリ関連フォルダやキャッシュがどれくらい膨らむかを示すため、**1 台の開発用 Mac** で読み取り専用の `du` 計測と CleanBit スキャンエンジン計測を行いました（`du` の数値はフォルダ全体の占有量であり、そのまま全部削除可能という意味ではありません）。

- **単体アプリのサポート・ツール領域（`du` 計測）：** VS Code の `~/Library/Application Support` フォルダ単体で **5.9 GB**、その他 `~/.codex` が **4.8 GB**、`~/.claude` が **1.5 GB**、`~/.local/share/claude` が **983 MB**（さらにローカルモデル用 `~/.cache/huggingface` が **17.7 GB**）。
- **CleanBit 読み取り専用スマートスキャン（サンドボックス外プローブ、所要 9.8 秒）：** 標準ルール全体で **160.57 GB** を検出し、うち **93.25 GB** を安全に整理可能な推奨対象と判定しました。内訳は、74 件の `App Caches`（`~/Library/Caches`）が **6.6 GB**、Chrome ディスクキャッシュが **4.92 GB**、Xcode `DerivedData` が **25.89 GB**、`iOS DeviceSupport` が **40.21 GB**（最新 2 版を保護しつつ **25.9 GB** を整理可能）、停止済みシミュレータ内キャッシュが **34.09 GB**（うち **27.06 GB** を整理可能）でした。

開発をしていない一般的な MacBook でも、使わなくなった Electron 製アプリ・チャットツール・クリエイティブ系アプリを 2〜3 本消した後の残留フォルダだけで、`~/Library/Application Support` と `~/Library/Caches` に 10〜30 GB が残り、灰色の **「システムデータ」** を押し上げることは珍しくありません。

## パート 1：Terminal 不要・Finder だけで Mac アプリを完全削除する 4 ステップ

コマンド操作を使いたくない方は、以下の 4 ステップを上から順に実行してください。通常ドラッグで入れたアプリであれば管理者パスワードも不要です。

### ステップ 1：アプリを完全に終了する（メニューバー常駐も含む）

1. 対象アプリを開いた状態で `Command + Q` を押すか、Dock のアイコンを右クリックして **「終了」** を選びます。
2. 画面右上の **メニューバー** に同じアプリの常駐アイコンが残っていないか確認し、あればそちらも終了します。
3. ゴミ箱に入れようとした際に「開いているため操作を完了できません」と表示された場合は、Spotlight から **アクティビティモニタ** を開き、アプリ名で検索してプロセスを選択 → 上部の停止（`X`）ボタン → **「終了」** をクリックします。

### ステップ 2：メーカー公式アンインストーラがあるか先に確認する

手動でゴミ箱へ移す前に、そのアプリに専用の公式アンインストーラが付属していないか確認します。特に初回インストール時に `.pkg` インストーラで Mac の管理者パスワードを入力したアプリ（Adobe Creative Cloud、Microsoft Office、Docker Desktop、VPN クライアント、プリンタ／オーディオドライバ、セキュリティソフト等）は必ず確認してください。

- **Finder → アプリケーション** にそのアプリのフォルダがあり、`Uninstall <アプリ名>` のような専用アプリが入っていればそちらを実行します（または配布元の `.dmg` や公式サイトのアンインストール手順を使用）。
- 公式アンインストーラを使えば、ゴミ箱ドラッグや App Sandbox アプリでは触れない **root 領域（`/Library/LaunchDaemons` やシステム機能拡張）** まで正しく解除できます。

### ステップ 3：アプリ本体（`.app`）を削除する

- **Web サイトから直接ダウンロードしたアプリ：** **Finder → アプリケーション** を開き、対象アプリを選んで `Command + Delete` を押す（または **ゴミ箱** へドラッグ）します。
- **Mac App Store から入れたアプリ：** **Launchpad** を開いてアイコンが揺れるまで長押しし、左上の `X` をクリックします。あるいは **Finder → アプリケーション** からゴミ箱へ移動します（パスワードまたは Touch ID の確認が出ます）。
- **Homebrew Cask で入れた場合（開発者向け）：** 管理の整合性を保つため、Terminal で `brew uninstall --cask <app-name>` を実行します。

### ステップ 4：Finder で `~/Library` の 4 大残留フォルダを確認して整理する

1. **Finder** をアクティブにして `Shift + Command + G`（フォルダへ移動）を押し、`~/Library` と入力して **Return** を押します（先頭のチルダ `~` を必ず入れてください。`/` 始まりのシステム側 `/Library` ではなく個人用ライブラリが開きます）。
2. まず残留ファイルの大半が集中する次の **4 大フォルダ**（＋サンドボックスアプリの場合は `Containers`）を確認します。
   - `~/Library/Application Support`
   - `~/Library/Caches`
   - `~/Library/Preferences`
   - `~/Library/Saved Application State`
   - （必要に応じて `~/Library/Containers`）
3. `Command + 2`（リスト表示）に切り替え、`Command + J`（表示オプション）から **「すべてのサイズを計算」** にチェックを入れると、巨大な残留フォルダが一目で分かります。
4. 先ほど削除したアプリ名、または逆ドメイン形式の Bundle ID（例：`com.vendor.appname`）と **確実に一致するファイル・フォルダだけ** を選び、`Command + Delete` で **ゴミ箱へ移動** します。

> [!WARNING]
> **`~/Library` 内で絶対に消してはいけないもの：**
> - **`com.apple.*` フォルダや macOS 基盤フォルダ**（`CloudKit`、`FontRegistry`、`Keychains`、`Mobile Documents` 等）は絶対に触らないでください。
> - **複数アプリ共通のメーカーフォルダ**（`Adobe`、`Microsoft`、`Google`、`JetBrains` 等）は、同じメーカーの別アプリを使い続ける場合は消さないでください。
> - **通常版と Beta／Canary 版の併用**（Chrome と Chrome Canary、VS Code と VS Code Insiders 等）では似た名前や共有データが存在するため、慎重に確認してください。
> - **ゴミ箱はすぐ空にしない：** まず 1 日ほど普段どおり Mac を使い、他のアプリに支障がないか確かめてからゴミ箱を空にしましょう。もし必要なファイルだった場合も、ゴミ箱で右クリック → **「戻す」** で元の場所へ復元できます。

## パート 2：読み取り専用 Terminal コマンドで正確な Bundle ID と残りファイルを調べる

Terminal に慣れている方は、`.app` 本体をゴミ箱へ移す **前** に正確な `CFBundleIdentifier` を調べておくと、同名誤爆を防げます。以下のコマンドはすべて **100% 読み取り専用（削除処理ゼロ）** です。

```bash
# 1. アプリをゴミ箱へ移す前に正確な Bundle ID を確認（読み取り専用）
mdls -name kMDItemCFBundleIdentifier -raw "/Applications/Example.app" && echo ""

# 2. 個人用 ~/Library 内で一致するフォルダ・ファイルを検索（Bundle ID を置き換え・読み取り専用）
find ~/Library -maxdepth 2 -iname "*com.vendor.example*" 2>/dev/null

# 3. ログイン時起動エージェント・システムデーモンに関連項目が残っていないか確認（読み取り専用）
ls -la ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons 2>/dev/null | grep -i "example"
```

手順 3 で先頭に `~` が付かない `/Library/LaunchDaemons` に項目が見つかった場合、それはシステム全体で動く root 権限の常駐サービスです。`.plist` ファイルだけ手動で消すのではなく、必ずメーカー公式のアンインストーラ（または公式手順の `launchctl bootout`）で解除してください。

アプリを消した後も灰色の「システムデータ」が数十〜数百 GB 残る場合は、[Mac の「システムデータ」を減らす安全な方法（2026）](/ja/guides/mac-system-data-huge-how-to-clear/) および [Mac のキャッシュ削除は安全？容量を減らす手順](/ja/guides/mac-cache-delete-safely/) もご参照ください。

## パート 3：CleanBit でアプリ削除と残留ファイル整理を安全に視覚化する

私は **CleanBit: Disk Space Cleaner**（v1.0.2、macOS 15 以降、日本語を含む 9 言語 UI 対応）を開発しています。**Mac App Store 専売・Apple App Sandbox 対応** のネイティブ SwiftUI アプリで、root パスワードも常駐バックグラウンドヘルパーも不要です。

CleanBit では、**これからのアプリ削除（「アプリ削除」タブ）** と **以前すでにゴミ箱へ捨てたアプリの孤立残留ファイル（「スマートスキャン」）** の両方を視覚的に確認できます。

![CleanBit のアプリ削除画面：アプリ本体・キャッシュ・初期未選択の個人データを分けて表示し、ゴミ箱へ移動](/assets/screens/en-uninstall.webp "CleanBit のアプリ削除画面では、再生成可能なキャッシュと個人データを明確に分け、削除対象をすべてゴミ箱へ移動します。")

1. **12 箇所の `~/Library` 関連ファイルを一覧表示：** **アプリ削除** タブを開き（初回のみ macOS 標準パネルで `/Applications` へのアクセスを許可）、対象アプリを選ぶと、`.app` 本体に加えて `Caches`・`Logs`・`Application Support`・`Preferences`（`ByHost` の正確な UUID ファイル含む）・`Saved Application State`・`HTTPStorages`・`WebKit`・`Cookies`・`LaunchAgents`・`Application Scripts`・`Containers`・`Group Containers` の 12 領域から一致する関連ファイルを一覧表示します。
2. **誤検出・共有アプリ家族を防ぐ厳格な保護設計：** CleanBit は正確な逆 DNS 形式 Bundle ID、10 文字 Team ID の Group Containers、および厳密なアプリ名一致のみで紐づけ、`code`・`sync`・`helper`・`cache`・`google`・`adobe` など 50 以上の汎用ワードは自動除外します。同一アプリ群の別チャネル（Beta／Canary 等）や関連アプリが残っている場合は共有データを保護します。さらに **v1.0.2** では、アンインストール残留検出を強化し、`.app` 名のインストーラエイリアスを除外するとともに、読み取り不可や外付けドライブ切断状態の不完全な `.app` が 1 つあっても他アプリの残留データ整理を誤ってブロックしないよう改善しました。
3. **個人データは初期未選択・すべて必ずゴミ箱へ移動：** キャッシュとログのみ初期選択され、**Preferences・Application Support・Containers・Group Containers・Saved Application State・Cookies・WebKit・LaunchAgents は初期状態で未選択** のため、必要な設定を誤って消すリスクを抑えられます。さらに、アプリ削除機能とスマートスキャンの残留ルールで削除する項目は **常にゴミ箱へ移動** されるため、後から Finder の「戻す」で復元できます。
4. **すでに数週間前に捨てたアプリの残りファイルを探す：** **スマートスキャン** を実行し、**「要確認」** 区分にあるアンインストール残留ルール（`Uninstalled App Data`・`Containers`・`Preferences`・`Network Storage`・`Web Data`）を確認します。いずれも初期未選択で、内容を確認して同意した項目だけがゴミ箱へ移動されます。

![CleanBit の削除前確認画面：ゴミ箱へ移動と完全に削除の件数・サイズを分離して提示](/assets/screens/en-confirm.webp "削除実行前の確認ダイアログで、ゴミ箱へ移動される項目と完全削除される項目の件数・容量を分けて確認できます。")

**料金：** スマートスキャン、容量分析、大きなファイル、重複ファイル検出、アプリ削除の事前確認、そして **最初の 2 回のクリーンは無料** です。継続して回数無制限で使う場合は、月額（US 参考 **$4.99**）・年額（US 参考 **$19.99**）・**買い切り Lifetime（US 参考 $29.99）** から選べます（日本円の正確な価格は Mac App Store 上の表示をご確認ください）。

> [!NOTE]
> **正直にお伝えしている App Sandbox の境界（CleanBit でできること・できないこと）：**
> - **Apple 標準アプリ・Mac App Store 経由のアプリ（iPhone／iPad アプリ含む）・CleanBit 自身：** `.app` 本体の削除は保護しているため行いません。Mac App Store アプリ本体の削除は Finder または Launchpad から行ってください。一方、関連キャッシュや個人ライブラリ側の残留データは CleanBit で確認・整理できます（他アプリの `~/Library/Containers` やゴミ箱・Safari キャッシュを調べる場合のみ、任意の **フルディスクアクセス（FDA）** が必要です。許可していないコンテナには一切アクセスしません）。
> - **root 権限のシステムファイル（`/Library/LaunchDaemons`・`/Library/Extensions`・`/Library/Application Support`）：** App Sandbox 内で動作し root 権限を持たないため、システム全体のデーモンやドライバは削除できません。`.pkg` で常駐サービスを入れたアプリは必ず公式アンインストーラをご利用ください。
> - メモリ解放や「Mac の高速化」、ウイルス対策といった機能は搭載していません。

**[Mac App Store で CleanBit を無料スキャン試用する →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## 関連ガイド・他言語版

- アプリ削除後に「システムデータ」やキャッシュをまとめて見直したい方：**[Mac の「システムデータ」を減らす安全な方法（2026）](/ja/guides/mac-system-data-huge-how-to-clear/)**・**[Mac のキャッシュ削除は安全？容量を減らす手順](/ja/guides/mac-cache-delete-safely/)**
- AppCleaner・Pearcleaner・CleanMyMac・DaisyDisk など他ツールとの違いを比較したい方：**[Mac クリーナーおすすめ比較（2026）：無料・買い切り・App Store サンドボックス版を検証](/ja/guides/best-mac-cleaner-apps-comparison/)**
- CleanBit の全体機能と安全設計：[CleanBit 日本語トップページ](/ja/) ／ 読み取り専用チェックツール：[Mac ディスクチェックツール](/tools/disk-check/)
- 英語・ドイツ語版ガイド：[How to Uninstall Apps on a Mac Completely（英語）](/guides/how-to-uninstall-apps-on-mac-completely/) ／ [Programme auf dem Mac komplett deinstallieren（ドイツ語）](/de/guides/programme-auf-mac-komplett-deinstallieren/)

## よくある質問（FAQ）

### Mac・MacBook でアプリをゴミ箱に入れるだけでは完全に消えませんか？
いいえ。`/Applications/アプリ名.app` をゴミ箱へ移すだけではアプリ本体しか削除されず、`~/Library/Caches`・`~/Library/Application Support`・`~/Library/Preferences`・`~/Library/Saved Application State`・`~/Library/Containers`・ログ・ログインヘルパーなどの関連ファイルが残ります。完全に整理するには、公式アンインストーラの利用、Finder での `~/Library` 確認、または専用のアンインストール機能を使います。

### アンインストール後の残りファイルは macOS のどこに保存されていますか？
通常インストールしたアプリの残りファイルは、主に個人用ライブラリ（`~/Library`）内の `Application Support`・`Caches`・`Preferences`（`ByHost` 含む）・`Saved Application State`・`Containers`・`Group Containers`・`Logs`・`HTTPStorages`・`WebKit`・`LaunchAgents` に保存されます。`.pkg` インストーラ経由のアプリは、システム側の `/Library/LaunchDaemons` や `/Library/Application Support` にファイルを置く場合もあります。

### `~/Library/Application Support` のフォルダは消しても安全ですか？
すでにアンインストール済みで、そのアプリのローカルデータ・制作プロジェクト・設定を今後復元する必要がないと **確実に判断できるフォルダだけ** なら削除可能です。現在使用中のアプリ、Apple 標準の `com.apple.*`、同じメーカーの別アプリが使う共有フォルダ（`Adobe`・`Microsoft` 等）は消さないでください。また、すぐ完全削除せずゴミ箱へ移して 1 日ほど様子を見ると安心です。

### Mac App Store 版のアプリや Apple 標準アプリはなぜ専用アンインストーラーで本体削除できないのですか？
Apple の **App Sandbox** 仕様により、Mac App Store 配布アプリは root 権限の要求やシステム保護領域（`/Library`）の変更ができず、CleanBit でも安全のため Apple 標準アプリや Mac App Store アプリの `.app` 本体削除をブロックしています。Mac App Store アプリ本体は Launchpad や Finder から削除し、キャッシュや `~/Library` の残りデータ確認（他アプリコンテナは任意のフルディスクアクセス許可時）に CleanBit を併用するのが最も安全です。

### 以前すでにゴミ箱へ捨てたアプリの残留データだけ後から見つけて消せますか？
はい。Finder で `Shift + Command + G` から `~/Library/Application Support`・`~/Library/Caches`・`~/Library/Preferences`・`~/Library/Saved Application State` を開き、サイズ順で不要な旧アプリ名フォルダを確認してゴミ箱へ移す方法と、**CleanBit のスマートスキャン** で「要確認」区分に検出されるアンインストール残留ルールから選んでゴミ箱へ移す方法があります。

### 無料の AppCleaner／Pearcleaner と CleanBit のどちらを選ぶべきですか？
Mac App Store 外から配布される無料のアプリ削除専用ツールだけを求めているなら、**AppCleaner**（ドラッグ＆ドロップの軽量フリーウェア）や **Pearcleaner**（ソース公開、孤立残留や Homebrew 対応）が定番です。一方、**Mac App Store の App Sandbox 版（root 不要・常駐ヘルパーなし）** で、アプリ削除に加えて日常キャッシュ整理、容量分析、重複検出、Xcode・`node_modules`・AI ツールキャッシュまで 1 本で管理したい場合（初回 2 回クリーン無料・買い切り選択可）は **CleanBit** が適しています。
