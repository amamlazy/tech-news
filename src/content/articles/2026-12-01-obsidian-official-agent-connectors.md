---
title: "ノートアプリ「Obsidian」に公式コネクター　Claude・ChatGPTなど多くのAIエージェントからノートを“知識”として使える"
summary: "Markdownでメモを書きためるノートアプリ「Obsidian」の開発元が、AIエージェントにObsidianの扱い方を教える公式の「Obsidian Connectors」を発表しました。ClaudeやChatGPT、Cursor、GitHub Copilotなどに対応する一方、アプリ本体には今後もAIを組み込まない方針だと窓の杜が伝えています。"
points:
  - "エージェントがObsidian流のMarkdownでノートを書き、Bases・Canvasファイルも作成・編集できる"
  - "オープンソース（MIT）のスキル集「obsidian-skills」が土台。各エージェントのプラグイン一覧から追加"
  - "Obsidian本体はAI非搭載・アカウント不要のまま。AIを使うかどうかは利用者が選ぶ"
category: ai
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/news/2160294.html"
publishedAt: "2026-12-01T06:35:00+09:00"
---
Obsidian（オブシディアン）は、Markdown（記号で見出しや箇条書きを表す書き方）でメモを書きためていくノートアプリです。メモ同士をリンクでつないで自分だけの知識の網を作れるのが特徴で、データは手元のファイルとして保存されます。

## 何が発表されたか

窓の杜によると、開発元のカナダDynalistは11月25日（現地時間）、「Obsidian Connectors」を発表しました。AIエージェントにObsidianの扱い方を教え、保管庫（Vault＝ノートをまとめたフォルダー）にたまったノートを知識データベースとして使わせられます。

対応するのは、Claude、ChatGPT、Antigravity、Cursor、GitHub Copilot、Grok Bot、Hermes、Kiro、Muse、OpenCodeなどです。コネクターを入れたエージェントは、次のことができるようになります。

- ウィキリンクや埋め込み、コールアウトなど、Obsidian流のMarkdownでノートを書く
- 表形式の「Bases」や、図を描く「Canvas」のファイルを作成・編集する
- 「Obsidian CLI」で、起動中のアプリのノートを検索・閲覧・管理する
- 「Obsidian Headless」で、デスクトップアプリなしで保管庫を同期・公開する

## 導入方法

土台は、同社がオープンソース（MITライセンス）で公開しているスキル集「obsidian-skills」です。Webページの本文をMarkdownで抜き出す「Defuddle」や、JSONやCSVのデータからMarkdownを作る「Knap」のスキルも入っています。

導入は、使っているエージェントのマーケットプレイスやプラグイン一覧で「Obsidian」を探して追加するだけです。Claudeなら公式のプラグインディレクトリから追加でき、Claude Codeではコマンドでも入れられます。ChatGPT向けのプラグインは、ChatGPT、Codex、Dotsで動きます。

なお、「obsidian-cli」のスキルを使うには、デスクトップ版で「Obsidian CLI」を有効にして起動しておき、エージェントがその端末でコマンドを実行できる必要があります。MarkdownやBases、Canvasのスキルは、保管庫のファイルを読み書きできるエージェントなら使えます。

## AIは「入れたい人だけ」

開発元が強調しているのは、Obsidian自体にはAIを組み込んでいないことです。アカウント登録も利用状況の収集もなく、AIを使いたくなければ初期状態のままでよい、としています。AIエージェントと連携させたい人だけが、エージェント側にコネクターを入れる仕組みです。自分のメモをAIに読ませるときは、どのフォルダーまでアクセスさせるかを決めておくと安心です。
