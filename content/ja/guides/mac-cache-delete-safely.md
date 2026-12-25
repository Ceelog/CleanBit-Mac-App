---
title: Mac のキャッシュ削除は安全？安全な消し方と容量を減らす手順（2026）
description: Mac のキャッシュ（~/Library/Caches・ブラウザ・Xcode）を安全に削除して容量を減らす手順を解説。Finder 操作、開発用 Mac の実測データ、注意点付き。
target_query: mac キャッシュ 削除
category: Mac ストレージ
date: 2026-12-01
updated: 2026-12-25
alt_en: is-it-safe-to-delete-library-caches-mac
image: /assets/screens/en-smart-scan.webp
ai_disclosure: CleanBit 開発者が AI 補助を用いて執筆し、1 台の開発用 Mac での実測データに基づいて作成しています。
---

**はい、`~/Library/Caches` 内のほとんどのサブフォルダやブラウザキャッシュは、アプリを終了（`Command + Q`）した上で中身だけ選んで削除すれば安全に整理できます。** 一方で、`~/Library/Caches` フォルダ自体やシステム側の `/Library/Caches`・`/System/Library/Caches` は触らないでください。GUI で削除対象と影響を事前に確認してからまとめて整理したい場合は、[Mac App Store の CleanBit](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)（スキャン・初回 2 回クリーン無料）でも確認できます。

キャッシュを削除するとアプリや Web サイトが次回起動時にデータを再生成するため、最初の起動だけ少し時間がかかることがあります。また、**キャッシュ削除は空き容量を増やすための作業であり、メモリ（RAM）解放や Mac 自体の処理速度向上を保証するものではありません。**

1 台の開発用 Mac で実際に計測したところ、CleanBit のスキャンエンジン（サンドボックス外のプローブ実行、所要 11.6 秒）が検出した **201.23 GB**（うち推奨クリーン対象 **130.22 GB**）の内訳は次の通りでした。一般的なアプリキャッシュは **9.26 GB**、Chrome のディスクキャッシュは **5.06 GB** だった一方、開発・AI 関連は Xcode `DerivedData` **35.66 GB**、古い `iOS DeviceSupport` **47.41 GB**（安全に整理可能な古い版 **33.19 GB**）、シミュレータ内キャッシュ **47.94 GB**（停止済みから **22 GB** 整理可能）、`uv` キャッシュ **17.46 GB**、`npm` キャッシュ **4.7 GB** に達しました。さらに `du` コマンドで個人フォルダ内を計測すると、**318 個の `node_modules` が合計 68.8 GB** を占めていました（`du` はフォルダ全体のサイズであり、そのまま全部消せる容量ではありません）。

> [!TIP]
> **削除前にまず読み取り専用で把握する:** コマンド操作だけで現在の占有箇所を把握したい場合は、削除処理ゼロの読み取り専用コマンドを生成できる [Mac ディスクチェックツール](/tools/disk-check/) をお試しください。視覚的に確認しながら整理したい方は **[Mac App Store で CleanBit を見る →](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)**

## 1. まず「どのキャッシュが容量を使っているか」を確認する

闇雲に消す前に、現在のキャッシュ容量を **読み取り専用** で確認しましょう。Terminal を開いて以下を実行してもファイルは 1 つも削除されません。

```bash
# ユーザーキャッシュ全体の合計サイズを確認（読み取り専用）
du -sh ~/Library/Caches

# ~/Library/Caches 内で容量が大きい上位 20 フォルダを表示
du -sh ~/Library/Caches/* 2>/dev/null | sort -h | tail -20
```

開発者の方で Xcode やパッケージマネージャを使っている場合は、あわせて以下も確認しておくと原因が特定しやすくなります。

```bash
du -sh \
  ~/Library/Developer/Xcode/DerivedData \
  ~/Library/Developer/Xcode/iOS\ DeviceSupport \
  ~/Library/Developer/CoreSimulator/Devices \
  ~/Library/Caches/Homebrew/downloads \
  ~/Library/Caches/pip \
  ~/.cache/uv 2>/dev/null
```

## 2. 消してよいキャッシュ・触らない場所の見分け方

macOS のキャッシュは保存場所によってリスクが大きく異なります。

| 保存場所 | 中身の例 | 削除して大丈夫？ | 削除したあとの影響 |
|---|---|---|---|
| `~/Library/Caches/<サードパーティ製アプリ>` | サムネイル、HTTP 画像キャッシュ、一時データ | **多くの場合 OK**（アプリ終了後） | 次回起動時に自動再生成（初回起動が少し遅くなる場合あり） |
| ブラウザキャッシュ（Safari / Chrome / Brave / Edge / Firefox） | Web ページの画像・スクリプト・一時ファイル | **OK**（ブラウザ終了後） | ページ再読み込み時に再取得。Cookie・履歴・パスワードは別管理 |
| 開発用キャッシュ（`Homebrew/downloads`、`pip`、`uv`、`DerivedData`） | ダウンロード済みパッケージやビルド中間生成物 | **OK**（ビルド停止中） | 次回ビルド・インストール時に再生成・再取得 |
| `~/Library/Caches` 内の要注意フォルダ（`com.apple.FontRegistry*`、`CloudKit*`、`com.apple.finder`、`pypoetry/virtualenvs*`、`ms-playwright*`、`JetBrains*`） | macOS 基盤 DB、Python 仮想環境、Playwright ブラウザ、IDE インデックス | **触らない（スキップ）** | フォント表示不具合、Finder/iCloud 同期不調、仮想環境やテスト環境の破損につながる |
| `/Library/Caches`（ルート直下） | 全ユーザー・常駐サービス共有のキャッシュ | **触らない** | 管理者権限が必要で、macOS 側が自動で管理しています |
| `/System/Library/Caches` | macOS 中核システムのキャッシュ（SIP 保護） | **絶対に触らない** | システム整合性保護（SIP）の対象です |
| APFS ローカルスナップショット（「システムデータ」肥大の一因） | Time Machine の一時ローカルスナップショット | **通常は触らない** | macOS が空き容量不足時に自動解放。サンドボックスアプリからは削除不可 |

## 3. Mac のキャッシュを手動で安全に削除する手順（Finder・ブラウザ・開発ツール）

一般の Mac ユーザーの方も開発者の方も、次の順番で進めるとトラブルを防げます。

### 手順 1：作業前に対象アプリを終了する（`Command + Q`）

アプリを起動したままキャッシュファイルを消すと、アプリがクラッシュしたり、ファイルハンドルが開いたままになって空き容量がすぐ戻らなかったりします。ブラウザ、エディタ、チャットアプリ、Xcode などは先に `Command + Q` で終了してください。

### 手順 2：Finder から `~/Library/Caches` を確認して整理する

1. **Finder** を開き、`Shift + Command + G`（フォルダへ移動）を押します。
2. `~/Library/Caches` と入力して **Return** を押します。
3. リスト表示（`Command + 2`）に切り替え、**サイズ** で並べ替えます（サイズが表示されない場合は `Command + J` で「すべてのサイズを計算」にチェック）。
4. **起動していない** サードパーティ製アプリのフォルダだけを個別に選びます（`com.apple.*`、パスワード管理、クラウド同期アプリ、IDE 関連、正体不明のフォルダは除外）。
5. `Command + Delete` で **ゴミ箱へ移動** します（`~/Library/Caches` フォルダ本体は絶対に消さないでください）。
6. 対象アプリを起動して正常に動くか確認してから、ゴミ箱を空にします。

### 手順 3：ブラウザキャッシュをログイン情報を残して削除する

- **Safari**: **Safari → 設定 → 詳細** で「Web デベロッパ用の機能を表示」をオンにし、`Option + Command + E`（または **開発 → キャッシュを空にする**）を実行します。Cookie やパスワードは消えません。
- **Chrome / Brave / Edge / Arc**: **閲覧履歴データの削除** を開き、**「キャッシュされた画像とファイル」のみ** にチェックを入れて実行します（Cookie やパスワードのチェックは外したままにします）。
- **Firefox**: **設定 → プライバシーとセキュリティ → Cookie とサイトデータ → データを消去** で **「一時的なキャッシュファイルとページ」のみ** を選択します。

### 手順 4：Xcode・パッケージマネージャのキャッシュは公式コマンドで減らす

開発ツールのキャッシュや古いシミュレータは、手動でフォルダを消すより公式コマンドを使う方が安全です。

```bash
# 使用不可になった古い Xcode シミュレータ整理
xcrun simctl delete unavailable

# Homebrew の古いダウンロードキャッシュを削除
brew cleanup --prune=all

# pip のキャッシュを削除
pip cache purge

# pnpm store の未参照パッケージを整理（~/Library/pnpm/store は手動削除しない）
pnpm store prune
```

> [!WARNING]
> **`rm -rf ~/Library/Caches/*` は一括実行しないでください。** 起動中アプリのキャッシュだけでなく、`com.apple.FontRegistry`・`CloudKit`・`pypoetry/virtualenvs`・`ms-playwright`・`JetBrains` などの重要データまでまとめて消してしまいます。必ずフォルダ名を確認して対象を絞ってください。

## 4. CleanBit で同じ作業を安全に行う（App Sandbox 対応）

毎回 Finder と複数コマンドを行き来する代わりに、削除前に「何がどれだけあり、消すとどうなるか」を画面上で確認したい場合は、私が開発している **CleanBit**（[Mac App Store で見る](https://apps.apple.com/app/apple-store/id6829159531?pt=127116872&ct=website-guides&mt=8)）をそのまま使えます。スキャンと容量分析は無料、**最初の 2 回のクリーンも無料** です。

1. **初回フォルダ許可とスマートスキャン：** 初回起動時にホームフォルダなど必要な範囲を標準パネルで許可し、スマートスキャンを実行します（現行 v1.0.2 はグループ単位の個別クリーンに対応し、日本語を含む 9 言語 UI をシステム言語に応じて自動表示します）。
2. **3 段階のリスク分類で中身を確認：** CleanBit は **「推奨」**（アプリキャッシュ・ブラウザキャッシュ・Xcode `DerivedData`・古い `iOS DeviceSupport`・停止中シミュレータ・12 種以上のパッケージキャッシュ）、**「要確認」**（初期状態で未選択・常にゴミ箱へ移動：`node_modules` / `target` / `.build` / `.venv` などのビルド成果物、`.dmg`/`.pkg` 古いインストーラ、古い Claude Code / Codex セッション）、**「表示のみ」**（削除不可：Ollama / LM Studio / Hugging Face のローカルモデル、`pnpm store`、Docker 仮想ディスク）に分けて表示します。
3. **二重チェックとゴミ箱保護：** 起動中アプリのキャッシュはスキャン時と削除直前の 2 回チェックして自動ロックし、`~/Library/Caches` 本体・Apple システムキャッシュ・300 以上の保護対象アプリ（パスワード管理、クラウド同期、IDE 等）は自動的に除外します。プロジェクト成果物や要確認項目は必ずゴミ箱へ移動するため戻せます（推奨キャッシュも設定でゴミ箱移動へ変更可能）。

![CleanBit のスマートスキャン画面：各カテゴリの内容と影響を確認し、起動中アプリのキャッシュを保護](/assets/screens/en-smart-scan.webp "CleanBit は各キャッシュの影響を平易な言葉で表示し、起動中アプリのキャッシュを自動で保護します。")

**正直にお伝えしている機能境界（できないこと）：** CleanBit は root 権限や常駐ヘルパーを使わず Apple の **App Sandbox** 内で動作するため、**APFS ローカルスナップショット、`/Library/Caches`、`/System/Library/Caches`、`/private/tmp`、iCloud Drive 同期ファイルには触れません。** また、メモリ解放や「Mac の高速化」といった機能は提供していません（macOS 15 以降対応、無料スキャン＋初回 2 回無料、買い切りプラン対応）。

他の Mac クリーナーとの違い（無料・買い切り・App Sandbox 対応の比較）を確認したい場合は、[Mac クリーナーおすすめ比較（2026）：無料・買い切り・App Store サンドボックス版を検証](/ja/guides/best-mac-cleaner-apps-comparison/) を、「システムデータ」肥大化の原因切り分けと APFS スナップショット確認手順は [Mac の「システムデータ」を減らす安全な方法（2026）](/ja/guides/mac-system-data-huge-how-to-clear/) を、不要アプリと `~/Library` 残りファイルの安全な完全削除手順は [Mac・MacBook アプリの完全な消し方・アンインストール方法](/ja/guides/mac-uninstall-apps-completely/) をご覧ください。英語でのさらに詳しい比較や開発者向けガイドが必要な場合は、[Mac App Store ディスククリーナー比較](/guides/best-disk-cleaners-mac-app-store/) や [開発者向けディスククリーナー比較（CLI & GUI）](/guides/best-developer-disk-cleaners-mac/) もあわせてご覧ください。

## よくある質問（FAQ）

### `~/Library/Caches` の中身を全部消しても大丈夫ですか？
フォルダ全体を一括で削除する `rm -rf ~/Library/Caches/*` は避けてください。一般的なサードパーティ製アプリのキャッシュは終了後なら整理して問題ありませんが、Apple のシステム用キャッシュ（`com.apple.FontRegistry`・`CloudKit`・`com.apple.finder`）、起動中アプリのキャッシュ、Python 仮想環境や Playwright ブラウザなどツール固有のデータは残す必要があります。

### キャッシュを削除するとパスワードやブックマークは消えますか？
純粋なキャッシュディレクトリ（`~/Library/Caches` やブラウザの「キャッシュされた画像とファイル」）だけを消す場合、パスワード・ブックマーク・ログイン状態は消えません。パスワードはキーチェーンやブラウザのプロファイル領域で管理されているため、ブラウザ側で「Cookie」や「パスワード」にチェックを入れない限り維持されます。

### キャッシュを消すと Mac は速くなりますか？
通常は速くなりません。キャッシュは本来、アプリやページの再読み込みを速くするためのデータです。削除の目的は **逼迫したディスク空き容量を取り戻すこと** であり、削除直後はキャッシュ再生成のため初回起動が少し遅くなる場合があります。

### 「システムデータ」が大きい場合もキャッシュ削除だけで減りますか？
一部は減りますが、すべてではありません。「システムデータ」の中にはユーザーキャッシュや Xcode・開発用キャッシュ以外に、APFS ローカルスナップショットやシステム更新一時ファイル、`coresymbolicationd` キャッシュが含まれることがあります。詳しい切り分けと安全な減らし方は [Mac の「システムデータ」を減らす安全な方法（2026）](/ja/guides/mac-system-data-huge-how-to-clear/) で解説しています。

### CleanBit で削除したファイルは復元できますか？
リスク区分によって決まっており、削除前の確認画面で「ゴミ箱へ移動」と「完全に削除」に分けて表示されます。「要確認」項目（古いインストーラ・`node_modules` 等のビルド成果物・AI セッション・アンインストール対象）は常にゴミ箱へ移動されるため元に戻せます。自動再生成される「推奨」キャッシュは初期設定で即時削除ですが、設定からゴミ箱移動へ切り替えることも可能です。
