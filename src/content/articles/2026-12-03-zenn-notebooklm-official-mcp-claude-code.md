---
title: "Claude Codeから公式MCPでNotebookLMにメモを入れる手順　「原本はGitに、NotebookLMは探すための写し」と決めた実践記"
summary: "300件を超えたメモ（スクラップ）を言い換えでも探せるよう、Claude CodeからGoogleの公式MCPサーバーでNotebookLMに写しを入れ、Geminiアプリで質問する仕組みを作ったZennの実践記事です。公式APIは作成と追加はできても質問や削除はできないこと、取り出すと書式が戻らないことなどを確かめ、原本はGitに残すと決めています。"
points:
  - "公式のGemini Notebook APIはプレビュー版で個人アカウントのみ。Workspaceのアカウントでは403エラー"
  - "アクセストークンは1時間で切れるため、Claude CodeのheadersHelperで接続のたびにヘッダーを作り直す"
  - "取り出したMarkdownは表やコードの書式が戻らず、画像はURLとIDだけ。原文の引用はGitから行う"
category: ai
sourceName: "Zenn（motowo）"
sourceUrl: "https://zenn.dev/motowo/articles/notebooklm-mcp-claude-code"
publishedAt: "2026-12-03T05:55:00+09:00"
---
これは、筆者が実際に環境を作って確かめたZennのハンズオン（実践）レポートです。NotebookLM（現在の正式名はGemini Notebook）は、入れた資料をもとにAIが出典付きで答えてくれるGoogleのサービスです。MCPは、AIエージェントが外部のツールやデータにつなぐための共通の取り決め（プロトコル）です。

## なぜ作ったか

筆者は記事のネタや下書きのメモをGitのリポジトリーで管理しています。文字列検索のgrepは言い換えに弱く、「Hiveを選んだ理由」と探しても「Pure Dartで依存がない」と書いたメモは見つかりません。そこで、内容で探せるNotebookLMに写しを入れることにしました。

## 公式APIと公式MCPでできること・できないこと（2026年11月時点）

- 公式APIは「Gemini Notebook API」で、正式版の前の公開プレビュー。個人のGoogleアカウントだけが使え、Google Workspaceのアカウントでは403エラー
- できるのは、ノートブックの作成・取得・一覧・名前変更と、ソース（資料）の追加・取得・一覧まで
- ノートブックへの質問、ソース本文の取り出し、削除はできない（削除はロードマップに予定あり）
- 質問はNotebookLMの画面か、Geminiアプリの「@Gemini Notebook」から。後者なら複数のノートブックをまたいで聞けた（筆者の環境で2冊・1回）

## 手順の要点

1. 使う個人アカウントでNotebookLMに一度ログインしておく（しないとノートブック作成で404エラー）
2. gcloud CLIでプロジェクトのAPIを有効にする

```bash
gcloud services enable notebook.googleapis.com --project="$PROJECT_ID"
```

3. 認証は、gcloudのADC（手元のプログラムが使うログイン情報）に、自分で作ったOAuthクライアント（種類はデスクトップアプリ）でログインする。gcloud標準のクライアントでは許可画面でブロックされたという。既存の設定を上書きしないよう、CLOUDSDK_CONFIGで別フォルダを使っている
4. リクエストには毎回、x-goog-user-projectヘッダーでプロジェクトIDを付ける（抜けると401か403）
5. 公式MCPは、Claude CodeのheadersHelper（接続のたびにヘッダーを作るコマンド）を使って登録する。トークンが1時間で切れても自動で作り直せる

```bash
claude mcp add-json --scope local gemini-notebook-api "$(cat <<EOF
{ "type": "http", "url": "https://notebook.googleapis.com/mcp", "headersHelper": "$HOME/.config/gcloud-notebook/mcp-headers.sh" }
EOF
)"
```

ソースの追加は非同期で、約13秒で使える状態になりました。追加は1ユーザーにつき1分に20回までなので、まとめて入れるときは間を空けます。

## 注意点と結論

入れたMarkdownを取り出して元と比べると、表やコードの書式は戻らず、画像はGoogle側のURLとIDの2行だけでした。そこで筆者は2026年11月28日、「原本はGitに置き、NotebookLMは探すための写し」と役割を分けると決めました。公式APIには削除も上書きもないため、新しい版を足して古い版は画面から消す、という手作業が残ります。また、ADCのログインはcloud-platformの範囲も必ず含むので、そのアカウントが権限を持つGoogle Cloudのプロジェクト全体に通じる点にも注意が必要です。外に出せない資料はNotebookLMに入れないように、とも書いています。
