---
title: "Cloudflare、全APIを1つで扱えるCLI「cf」1.0を正式公開　2,900超のコマンド、AIエージェントでも使いやすく"
summary: "Cloudflareが、同社のサービス全体を1つのコマンドラインツールから操作できる「Cloudflare CLI（cf）」のバージョン1.0を正式公開しました。APIの仕様から自動生成した2,900以上のコマンドを持ち、人間だけでなくAIエージェントが使うことも前提に設計されています。"
points:
  - "コマンドはAPIの仕様から自動生成され、結果はJSONで出力。全コマンドが--dry-runに対応"
  - "設定ファイルはwrangler.jsonc/tomlからTypeScriptの「cloudflare.config.ts」へ"
  - "既存のWranglerプロジェクトは「cf migrate」で移行でき、今後は全プロジェクトでcfを推奨"
category: backend
sourceName: "Cloudflare"
sourceUrl: "https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/"
publishedAt: "2026-12-11T08:10:00+09:00"
---
Cloudflareは、CDN（Webサイトの配信を速くする仕組み）やサーバーレス実行環境「Workers」、ストレージ「R2」などを提供する会社です。これまでWorkersの開発には「Wrangler」というCLI（コマンドで操作するツール）を使ってきましたが、その後継となる「cf」が正式版になりました。

## なぜ新しいCLIを作ったのか

GIGAZINEによると、CloudflareはWranglerの利用に占めるAIエージェントの割合が2025年には1桁台だったのに、2026年3月に25%、9月末には48%まで増えたと説明しています。Wranglerは製品ごとにコマンドが作られていて名前の付け方がばらばらだったため、API全体の仕様から直接コマンドを生成する方式に切り替えたといいます。

## cf 1.0の主な特徴

- **2,900以上のコマンド**：すべてCloudflare APIの仕様から生成され、操作の形がそろっている
- **機械が読みやすい出力**：結果はJSONで標準出力に、進行状況などは標準エラーに分けて出す。シェルのパイプやAIエージェントで扱いやすい
- **自然文でコマンド検索**：`cf cli search "create a DNS record"`のように、やりたいことからコマンドを探せる（ログイン不要、ローカルで実行）。`cf docs search`で最新ドキュメントも検索できる
- **--dry-run**：すべてのAPIコマンドで、実際に送る前にリクエスト内容を確認できる

## 設定ファイルとビルドの変化

いちばん大きな変化は、設定ファイルが`wrangler.jsonc`や`wrangler.toml`から、TypeScriptで書く`cloudflare.config.ts`に変わることです。エディターやAIエージェントが型チェックや入力補完で設定ミスを事前に見つけられ、ステージングと本番の切り替えも1つのファイルの中で書けます。

ビルドは「Vite 8」とRust製のバンドラー「Rolldown」を使うCloudflare Viteプラグイン2.0（こちらも正式版）と連携します。`cf build`で作った成果物を`cf deploy --prebuilt`でそのまま配備できるので、CIで「1回ビルドして同じものを配る」流れが作れます。

## 移行の方法

インストールは`npm install --global cf@latest`などで行えます。既存のWranglerプロジェクトは、`cf migrate --dry-run`で変更内容を確かめてから`cf migrate`を実行すると、設定を`cloudflare.config.ts`に変換してくれます。Cloudflareは今後、新規・既存を問わずすべてのプロジェクトでcfの利用を勧めるとしています。リリース候補版から更新する場合は、一部コマンド名の変更（`cf update`→`cf self-update`など）に注意が必要です。
