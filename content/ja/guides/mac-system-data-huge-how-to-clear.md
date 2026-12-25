---
title: Mac システムデータの減らし方｜肥大化の原因と安全な整理手順（2026）
description: Mac のシステムデータが 100GB 以上に肥大化したときの安全な減らし方を解説。Terminal 不要の Finder 手順、APFS スナップショット・coresymbolicationd 確認、開発用 Mac 実測値付き。
target_query: mac システムデータ 減らす
category: Mac ストレージ
date: 2026-12-08
updated: 2026-12-25
alt_slug: mac-system-data-huge-how-to-clear
alt_en: mac-system-data-huge-how-to-clear
alt_de: mac-systemdaten-und-cache-sicher-loeschen
image: /assets/screens/en-space.webp
ai_disclosure: CleanBit 開発者が AI 補助を用いて執筆し、1 台の開発用 Mac での実測データに基づいて作成しています。
---

**macOS の「システムデータ」は、アプリ・書類・写真・メールなど明確なカテゴリに収まらないファイル全般の合計です。中身は大きく「`~/Library` 内のキャッシュ・アプリ残留・開発データなど自分で安全に減らせるユーザー領域」と、「APFS ローカルスナップショット・保留中の OS アップデート・`/System/Library/Caches` など macOS 側が管理する領域」に分かれます。** まずは Terminal を使わない Finder・システム設定の手順でユーザー領域を整理でき、視覚的に中身と影響を確認しながらまとめて整理したい場合は、App Sandbox 対応の **[Mac App Store 版 CleanBit](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**（スキャン無制限・初回 2 回クリーン無料）も使えます。一方、APFS スナップショットやシステム保護領域はどのサンドボックスアプリでも直接削除できないため、macOS 標準機能や Apple 公式コマンドで確認します。

**システム設定 → 一般 → ストレージ** を開いたときに、灰色の **「システムデータ」** が 80 GB、150 GB、あるいは 300 GB 以上を占めていると、思わず強いコマンドや一括削除ツールで消したくなります。しかし、システムデータには消してよいキャッシュと OS 管理領域が混在しているため、**「自分で安全に減らせる部分」と「OS に任せる部分」を切り分けること** が最も確実で安全な近道です。

> [!TIP]
> **1 ファイルも消さずに原因を把握する：** インストール不要・削除処理ゼロの読み取り専用コマンドを自動生成したい方は [Mac ディスクチェックツール（`du`・`tmutil`・`symbolscache status` 対応）](/tools/disk-check/) を使えます。画面上でフォルダ容量と安全区分を確認したい方は **[Mac App Store で CleanBit を無料スキャン試用する →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## Mac の「システムデータ」が肥大化する 3 つの正体

macOS のストレージ画面では「システムデータ」の内訳が表示されないため原因が見えにくくなります。実務上、肥大化している Mac のほとんどは次の 3 層に分類できます。

| 層（分類） | よくある肥大化の原因 | 主な保存場所 | 手動で減らして安全？ | App Sandbox クリーナーで整理可能？ |
|---|---|---|---|---|
| **日常のユーザー領域** | アプリ・ブラウザキャッシュ、削除済みアプリの残留データ、ログ、メール／メッセージの重い添付ファイル、古い `.dmg`/`.pkg` インストーラ | `~/Library/Caches`、`~/Library/Application Support`、`~/Library/Containers`、`~/Library/Logs`、`~/Downloads` | **はい**（起動中アプリを終了し、中身を確認してからゴミ箱へ） | **はい**（許可したホームフォルダ内；ゴミ箱・Safari・他アプリコンテナは任意のフルディスクアクセスで対応） |
| **開発・AI ツールの領域** | Xcode `DerivedData`、古い `iOS DeviceSupport`、`CoreSimulator/Devices`、`npm`/`uv`/Homebrew キャッシュ、`node_modules`、Claude Code／Codex セッション、Docker `Docker.raw`、ローカル AI モデル | `~/Library/Developer`、`~/.npm`、`~/.cache/uv`、`~/.claude`、`~/.codex`、各プロジェクトフォルダ、`~/.cache/huggingface` | **多くは可**（Docker や `pnpm store` は公式 CLI を使用；ローカルモデルは再ダウンロード不要なら残す） | **キャッシュ・ビルド成果物・AI セッションは可**（CleanBit ではローカルモデル・`pnpm store`・Docker 仮想ディスクは**表示のみ・削除不可**） |
| **macOS システム管理・root 専用領域** | **APFS ローカルスナップショット（Time Machine）**、保留中の macOS アップデート、`/private/tmp`、root 所有の `/System/Library/Caches/com.apple.coresymbolicationd/data`、iCloud Drive のローカル保持データ | ホームフォルダ外（APFS ボリュームメタデータ、`/System/Library/Caches`、`/Library/Caches`） | **`rm -rf` は厳禁**（macOS の自動解放・再起動・Finder「ダウンロードを削除」・Apple 標準 `symbolscache` で対処） | **いいえ**（Apple の App Sandbox 外のため、サンドボックス版アプリは削除できません） |

## 1 台の開発用 Mac で実測した「システムデータ」周辺の内訳

ホームフォルダ内のキャッシュや開発データがどれほど急速に膨らむかを示すため、**1 台の開発用 Mac** で読み取り専用スキャンと `du` 計測を行った最新の実測値（2026 年 12 月計測）を共有します。

- **CleanBit スキャンエンジン（サンドボックス外プローブ、所要 11.6 秒）**：合計 **201.23 GB** を検出し、うち **130.22 GB** を安全に整理可能な推奨対象として特定しました。
  - **日常キャッシュ：** アプリキャッシュ（`~/Library/Caches`）**9.26 GB** ＋ Chrome ディスクキャッシュ **5.06 GB**
  - **Xcode・シミュレータ関連：** Xcode `DerivedData` **35.66 GB**、古い `iOS DeviceSupport` **47.41 GB**（最新 2 版を保護しつつ **33.19 GB** を整理可能）、シミュレータ内キャッシュ **47.94 GB**（停止済みから **22 GB** を整理可能）、Xcode Archives **2.66 GB**（要確認）
  - **パッケージマネージャ：** `uv` キャッシュ **17.46 GB**、`npm` キャッシュ **4.7 GB**、Bun キャッシュ **829.1 MB**、SwiftPM キャッシュ **629.2 MB**（**563 MB** 整理可能）、Homebrew ダウンロード **406.2 MB**、`pnpm store` **8.32 GB**（表示のみ：`pnpm store prune` で整理）
  - **AI ツール・ローカルモデル：** 古い Claude Code バージョン **1.03 GB**（整理可能 **667 MB**）、Claude デスクトップキャッシュ **57.5 MB** ＋ Hugging Face モデル **19.05 GB**（表示のみ・削除不可）＋ PyTorch モデルキャッシュ **377.7 MB**（表示のみ）
- **同一 Mac での `du` 計測（フォルダ全体の占有サイズであり、そのまま全部消せる容量ではありません）：** ホーム内の 318 個の `node_modules` が合計 **68.8 GB**、`CoreSimulator/Devices` が **73.8 GB**、VS Code の Application Support が **6.6 GB**、`~/.codex` が **5.0 GB**、`~/.claude` が **1.5 GB**。

開発をしていない一般的な Mac でも、ブラウザキャッシュ、削除済みアプリの `~/Library/Application Support` 残留フォルダ、メッセージ／メールの動画添付ファイル、古い `.dmg` だけで 20〜60 GB に達するケースは珍しくありません。

## パート 1：Terminal を使わずに「システムデータ」を減らす 5 ステップ（Finder・システム設定）

コマンド操作に慣れていない日常ユーザーの方は、まず以下の 5 つを上から順に試してください。管理者パスワードや危険なシステム変更は一切不要です。

### ステップ 1：ストレージ計算の完了を待ち、標準カテゴリから整理する

1. **システム設定 → 一般 → ストレージ** を開き、2〜3 分待ちます（Spotlight の再計算中は未分類のデータが一時的に「システムデータ」へ合算されて大きく見えることがあります）。
2. **「書類」** の横にある情報ボタン（`i`）から大容量ファイルや古いダウンロードを確認します。
3. **「メッセージ」** と **「メール」** の `i` ボタンを開き、不要になった巨大な動画・画像添付ファイルを整理します。
4. **「ゴミ箱を自動的に空にする」** をオンにするか、すでにゴミ箱へ入っている古いファイルを空にします。

### ステップ 2：ダウンロードフォルダの古いインストーラを片付ける

すでにインストールを終えた `.dmg`・`.pkg`・`.iso`・`.xip` ファイルは、1 本で 500 MB〜数 GB を占有したまま残りがちです。

1. **Finder → ダウンロード** を開き、`Command + 2`（リスト表示）に切り替えます。
2. **サイズ** で並べ替えるか、検索欄で `.dmg` / `.pkg` を絞り込みます。
3. 不要なインストーラを `Command + Delete` でゴミ箱へ移動し、確認後にゴミ箱を空にします。

### ステップ 3：Finder から `~/Library/Caches` と `~/Library/Application Support` を安全に確認する

1. まず開いているアプリをすべて終了（`Command + Q`）します（起動中のキャッシュを消すと不具合や再膨張の原因になります）。
2. Finder で `Shift + Command + G`（フォルダへ移動）を押し、`~/Library/Caches` と入力して **Return** を押します。
3. リスト表示（`Command + 2`）にして `Command + J` を開き、**「すべてのサイズを計算」** にチェックを入れます。
4. サイズが大きいフォルダのうち、**起動していない明確なサードパーティ製アプリのフォルダだけ** を選びます（`com.apple.*`、パスワード管理、クラウド同期、正体不明のフォルダはスキップ）。`Command + Delete` でいったん **ゴミ箱へ移動** し、アプリが正常起動することを確認してからゴミ箱を空にします（詳しいフォルダ別ルールは [Mac のキャッシュ削除は安全？容量を減らす手順](/ja/guides/mac-cache-delete-safely/) をご覧ください）。
5. 次に `Shift + Command + G` で `~/Library/Application Support` を開き、**すでにアンインストール済みのアプリが残した巨大フォルダだけ**（旧動画編集ソフトや削除済みゲーム等）を同様に確認します。現在使っているアプリのフォルダは絶対に消さないでください。

### ステップ 4：iCloud Drive のローカル保持だけを手放す（クラウドから消さない）

iCloud Drive のファイルがローカル SSD を圧迫している場合は、**Finder → iCloud Drive** でオフライン不要な大容量フォルダを右クリックし、**「ダウンロードを削除」** を選びます。クラウド上にはデータを残したまま Mac の空き容量だけを取り戻せます（**「ゴミ箱に入れる」は全デバイスから消えるため絶対に選ばないでください**）。

### ステップ 5：保留中の macOS アップデートを完了し、Time Machine 接続後に再起動する

- ダウンロード済みの **macOS アップデート** は適用するまで 10〜20 GB がシステムデータに留まります。
- **Time Machine** を使っている場合、バックアップ用外付けドライブを接続して 1 回バックアップを完了させると、溜まっていた **APFS ローカルスナップショット** が整理されやすくなります。
- 最後に **Mac を再起動** すると、`/private/tmp` や一時的なスワップファイルが macOS によって解放されます。

## パート 2：見えない 100 GB 超を特定する読み取り専用 Terminal チェック

パート 1 を試しても「Finder で見える合計容量とストレージ画面の差が 50〜200 GB 以上ある」という場合は、Terminal で次の **100% 読み取り専用コマンド** を実行して隠れた原因を特定します。いずれもファイルを 1 つも削除しません。

### 1. APFS ローカルスナップショットの有無を確認する

```bash
# ローカルの APFS スナップショット一覧を表示（読み取り専用）
tmutil listlocalsnapshots /
```

`com.apple.TimeMachine.*` が大量に並んでいる場合、大きなファイルを削除した直後でもスナップショットがデータブロックを保持しているため、システムデータが減らないことがあります。通常は空き容量が逼迫すると macOS が自動で解放しますが、急ぐ場合は macOS に対して安全に間引きを依頼できます。

```bash
# 任意：macOS に最大 20 GB 分のローカルスナップショット解放を依頼
tmutil thinlocalsnapshots / 20000000000 1
```

### 2. root 専用 `coresymbolicationd` キャッシュ肥大を確認する（`sudo` 不要）

開発やテストでアプリのクラッシュ・Xcode テストが頻発した Mac では、root 所有の `/System/Library/Caches/com.apple.coresymbolicationd/data` が **100〜200 GB 以上** に膨れ上がることがあります。通常の `du` やサンドボックスアプリからは中身が見えないため、「どこにも巨大フォルダがないのにシステムデータだけ 200 GB」という現象の典型的な盲点です。

サイズ確認だけであれば **`sudo` なし** で Apple 標準の `symbolscache` コマンドが使えます。

```bash
# coresymbolicationd シンボルキャッシュの現在サイズを確認（読み取り専用・root 不要）
symbolscache status
```

数百 MB 程度であれば正常なので触る必要はありません。数十〜数百 GB に異常肥大している場合のみ、Apple 標準コマンド（`sudo symbolscache delete`）でクリアして再起動してください。

### 3. 外付けドライブ切断による `/Volumes` の隠しフォルダを確認する

外付け Time Machine ドライブ等が書き込み途中で抜けた場合、内蔵 SSD の `/Volumes/<ドライブ名>` に数百 GB が書き込まれ、再接続時にマウントで隠れて「システムデータ」だけ異常に増えるケースがあります。外付けドライブをすべて安全に取り外した状態で `ls -la /Volumes`（読み取り専用）を実行し、起動ボリュームへのシンボリックリンク以外に不審な実フォルダが残っていないか確認してください（サンドボックス版アプリは `/Volumes` マウント領域には介入できません）。

### 4. `~/Library` 内で最も容量を使っている上位フォルダを調べる（読み取り専用）

```bash
# ユーザー Library 内の容量上位 15 フォルダを表示（読み取り専用）
du -sh ~/Library/* 2>/dev/null | sort -hr | head -15
```

`~/Library/Developer`・`~/Library/Caches`・`~/Library/Containers` が上位を占めていた場合は、[Mac のキャッシュ削除ガイド](/ja/guides/mac-cache-delete-safely/) や英語の専門ガイド（[Xcode `DerivedData`](/guides/is-xcode-deriveddata-safe-to-delete/)、[`iOS DeviceSupport`・シミュレータ](/guides/ios-devicesupport-and-simulators-disk-space-mac/)、[`node_modules` 整理](/guides/how-to-find-and-delete-old-node-modules-on-mac/)、[Claude Code / Cursor / Codex](/guides/claude-code-cursor-codex-disk-space-mac/)、[Git worktree](/guides/claude-code-worktrees-disk-space-mac/)）もご活用ください。

## パート 3：ユーザー領域の「システムデータ」を CleanBit で視覚的に確認・整理する

私は **CleanBit: Disk Space Cleaner**（v1.0.2、macOS 15 以降、日本語を含む 9 言語 UI 対応）を開発しています。**Mac App Store 専売・Apple App Sandbox 対応** のネイティブ SwiftUI アプリで、root パスワードも常駐バックグラウンドヘルパーも不要、フルディスクアクセスも任意です。v1.0.2 では一部の不完全なアプリや外付けディスク上のリンク切れアプリが存在しても他アプリの残留データ整理をブロックしないよう、アンインストール検出もさらに安定化しました。

中身の見えない「システムジャンク」を 1 ボタンで消すのではなく、CleanBit では次の 3 ステップでユーザー領域のシステムデータを安全に整理できます。

1. **無料のスマートスキャンで 3 段階に仕分け：** 検出結果を **「推奨」**（アプリキャッシュ〔起動中アプリは自動ロック〕、ブラウザキャッシュ〔Cookie・履歴・パスワードは触らない〕、Xcode `DerivedData`、古い `iOS DeviceSupport`、停止済みシミュレータキャッシュ、12 種以上のパッケージキャッシュ、古い Claude Code バージョン）、**「要確認」**（初期未選択・**必ずゴミ箱へ移動**：古い `.dmg`/`.pkg` インストーラ、削除済みアプリ残留、Git 追跡を自動除外した `node_modules`/`target`/`.build`/`.venv`、期間指定できる Claude Code／Codex セッション）、**「表示のみ」**（Hugging Face・Ollama・LM Studio 等のローカルモデル、`pnpm store`、Docker 仮想ディスク：把握専用で削除不可）に分けて表示します。
2. **「容量分析」で巨大フォルダを階層ドリルダウン：** Terminal を使わずにホームフォルダ内のどのディレクトリが何十 GB 占めているかをツリー表示で追いかけられ、**「大きなファイル」** やバイト完全一致の **「重複ファイル」**（各組最低 1 つを必ず保持）も同時に確認できます。
3. **削除直前の確認画面で「ゴミ箱へ移動」と「完全に削除」を明確分離：** 実行直前にパス・ファイル実体・起動状態を再チェックし、ゴミ箱行きと完全削除の件数・サイズを分けて提示します（推奨キャッシュも設定でゴミ箱移動へ変更可能）。ファイル名・パス・内容が Mac の外へ送信されることはありません。

![CleanBit の容量分析画面：ホームフォルダ内の大容量ディレクトリを階層ごとに確認](/assets/screens/en-space.webp "CleanBit の容量分析なら、Terminal を使わずにホームフォルダ内の巨大ディレクトリを階層ごとに確認できます。")

![CleanBit の削除前確認画面：ゴミ箱へ移動と完全に削除を明確に分離して表示](/assets/screens/en-confirm.webp "要確認項目・ビルド成果物・AI セッション・アンインストール対象は必ずゴミ箱へ移動され、実行前に内訳が明示されます。")

**料金：** スマートスキャン、容量分析、大きなファイル・重複確認、さらに **最初の 2 回のクリーンは無料**（アカウント登録不要）です。継続して回数無制限で使う場合は、月額（US 参考 $4.99）・年額（US 参考 $19.99）・**買い切り Lifetime（US 参考 $29.99）** から選べます（日本円の実価格は Mac App Store 上の表示をご確認ください）。

> [!NOTE]
> **正直にお伝えしている App Sandbox の境界（CleanBit では消せないもの）：** CleanBit は root 権限を使わず Apple の App Sandbox 内で動作するため、**APFS ローカルスナップショット、保留中の macOS アップデート、`/System/Library/Caches`（`com.apple.coresymbolicationd` を含む）、`/Library/Caches`、`/private/tmp`、iCloud Drive 同期ファイルは削除できません。** また、メモリ解放や「Mac の高速化」、ウイルス対策といった誇張機能は搭載していません。

**[Mac App Store で CleanBit を無料スキャン試用する →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## 関連ガイド・ツール比較

- 削除済みアプリの残りファイル（`~/Library/Application Support` 等）を安全に片付けたい方：**[Mac・MacBook アプリの完全な消し方・アンインストール方法（`~/Library` 残りファイル対策）](/ja/guides/mac-uninstall-apps-completely/)**
- 日本語で無料・買い切り・App Sandbox 版の違いを比較したい方：**[Mac クリーナーおすすめ比較（2026）：無料・買い切り・App Store サンドボックス版を検証](/ja/guides/best-mac-cleaner-apps-comparison/)**
- `~/Library/Caches` やブラウザキャッシュの個別手順を知りたい方：**[Mac のキャッシュ削除は安全？容量を減らす手順と開発用キャッシュの整理方法](/ja/guides/mac-cache-delete-safely/)**
- CleanBit の機能と安全設計の全体像：[CleanBit 日本語トップページ](/ja/)
- インストール不要で現在の占有箇所を Terminal で確認したい方：[Mac ディスクチェックツール（読み取り専用）](/tools/disk-check/)
- 英語・ドイツ語版ガイド：[Mac "System Data" Is Huge: What It Is and How to Clear It Safely（英語）](/guides/mac-system-data-huge-how-to-clear/) ／ [Mac Systemdaten bereinigen & Cache sicher leeren（ドイツ語）](/de/guides/mac-systemdaten-und-cache-sicher-loeschen/)

## よくある質問（FAQ）

### Mac の「システムデータ」が 100 GB 以上に肥大化するのはなぜですか？
macOS はアプリ・書類・写真・メールに当てはまらないデータをまとめて「システムデータ」に集計します。100 GB を超える主な原因は、**APFS ローカルスナップショット（Time Machine）**、`~/Library/Caches` や `~/Library/Application Support` に溜まったキャッシュ・削除済みアプリの残留データ、**Xcode の `DerivedData` やシミュレータ**、Docker 仮想ディスクやローカル AI モデル、適用待ちの macOS アップデート、そしてクラッシュが多い環境での `com.apple.coresymbolicationd` 肥大などです。

### Mac の「システムデータ」は削除しても安全ですか？
`/System`・`/Library/Caches`・`/private/var` などのシステムフォルダを闇雲に削除するのは危険です。一方で、ホームフォルダ内の確認済みユーザー領域（不要な `.dmg`/`.pkg` インストーラ、アプリ終了後のサードパーティ製キャッシュ、削除済みアプリの残留フォルダ、再生成可能な Xcode／パッケージキャッシュ）をゴミ箱経由で整理するのは安全です。

### ゴミ箱を空にしても「システムデータ」が減らないのはなぜですか？
主な理由は 2 つあります。1 つ目は **APFS ローカルスナップショット** が削除済みファイルのブロックを保持し続けているケースで、Time Machine バックアップを完了するか空き容量が減ると macOS が自動解放します。2 つ目は **ストレージ画面の集計遅延** で、Spotlight のインデックス更新が終わるまで数分待つ、または再起動することで表示が反映されます。

### APFS スナップショットや `coresymbolicationd` が原因か確認する方法は？
`sudo` を使わない 2 つの読み取り専用コマンドで確認できます。`tmutil listlocalsnapshots /` でローカルの Time Machine スナップショット一覧を、`symbolscache status` で root 所有の `com.apple.coresymbolicationd` キャッシュ容量を確認できます。どちらもファイルを削除しません。

### Mac App Store のクリーナーアプリで「システムデータ」は全部消せますか？
いいえ。Mac App Store で配布されるアプリはすべて Apple の **App Sandbox** 内で動作し root 権限を持たないため、APFS ローカルスナップショットや `/System/Library/Caches`、OS アップデート一時領域には触れません。CleanBit のようなサンドボックスアプリが担うのは、ホームフォルダ内にあるユーザーキャッシュ・残留ファイル・古いインストーラ・開発／AI データの安全な可視化と整理です。

### 「システムデータ」を減らすと Mac の動作は速くなりますか？
空き容量が十分にある Mac でキャッシュを消しても、CPU 性能が上がったり RAM が増えたりすることはありません（キャッシュ再生成のため初回起動はむしろ少し遅くなることがあります）。一方で、SSD の空き容量が 10〜15% 未満まで逼迫している状態では、空き容量を回復することで macOS の仮想メモリ（スワップ）やアップデート処理の余裕が戻り、不安定さやフリーズの解消につながります。
