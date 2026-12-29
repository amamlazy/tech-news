---
title: "【やってみた】Claude Codeのhookでデプロイを環境ごとに制御　仕組みが壊れたときに止まらない落とし穴も検証"
summary: "Qiitaのkanautechさんが、Claude Codeによるデプロイを開発環境では許可し、検証環境では確認、本番環境では停止する仕組みを作りました。hookのファイルがなくなった場合、設定によっては本番向けの処理が実行されてしまうことも確かめています。"
points:
  - "PreToolUseのhookで、コマンド実行前に許可・確認・拒否を判断"
  - "onFailureをblockにすると、hook自体が失敗したときも停止する"
  - "hookだけに頼らず、本番の認証情報をAIの実行環境に置かない"
category: ai
sourceName: "Qiita"
sourceUrl: "https://qiita.com/kanautech/items/5b367dc1972a4fc8cfbd"
publishedAt: "2026-12-30T07:10:09+09:00"
---

Claude Codeは、Anthropicが提供する、プログラムの作成やコマンドの実行を手伝ってくれるAIツールです。この記事は、kanautechさんがQiitaに投稿した、hook（決まったタイミングで自動的に呼ばれる追加処理）を使ってデプロイ（作ったソフトをサーバーに反映すること）を制御するハンズオン記事の紹介です。

## 環境ごとに処理を分ける

著者は、文字を表示するだけの見本用スクリプト `deploy.sh` を用意しました。CLAUDE.mdに文章で禁止事項を書いても、実行そのものを止める仕組みにはなりません。そこで、コマンドを実行する前に呼ばれる `PreToolUse` のhookを作りました。

開発用のdevは許可、確認用のstagingは人に確認、本番のproductionは拒否する設定です。決めた形以外のコマンドも拒否し、拒否するときは、変更点の要約を書いて担当者に依頼するようClaudeに伝えます。判断処理は `node --test` で7通りをテストしています。

## hookが壊れたときの動作

hookのファイルを移動し、設定だけが残った状態でも試しています。事前に実行を許可してあった場合、`onFailure` を書かないときや `continue` のときは、本番向けのコマンドが実行されました。`"block"` にすると停止しました。`onFailure` はClaude Code 2.1.295以降で使えます。

```json
{
  "type": "command",
  "command": "node \"$CLAUDE_PROJECT_DIR/.claude/hooks/deploy-gate.mjs\"",
  "onFailure": "block"
}
```

これは `.claude/settings.json` のhook設定の一部です。hookが壊れている間は、対象になるほかのBashコマンドもすべて止まります。また、画面のない非対話モードでは確認に答える人がいないため、stagingへの実行も行われませんでした。

## 著者の結論

このhookは、スクリプト名を含まない別の経路からの実行までは防げません。プロジェクト内の設定は利用者が無効にすることもできます。著者は、hookを間違いに早く気づくための柵と考え、本番の認証情報をClaude Codeが動く環境に置かず、デプロイ先でも承認を求めるよう勧めています。導入時には、正常な場合だけでなく、hookが壊れた場合も試す手順を示しています。
