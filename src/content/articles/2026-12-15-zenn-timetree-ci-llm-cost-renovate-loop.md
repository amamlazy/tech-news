---
title: "【実践】週末にCIがLLMを呼び続けて15万円　TimeTreeのエンジニアが原因と止血策を公開"
summary: "TimeTreeのバックエンドエンジニアが、週末に誰もいない間にCI（自動テスト）がAIのGeminiを約16.5万回呼び出し、約15万円かかった経緯をZennで報告しています。依存更新ツールRenovateと自作ワークフローの無限ループが原因で、再発防止の設定も具体的に紹介しています。"
points:
  - "約25時間でCIが1,586回実行され、1回あたりGeminiを104回呼んでいた"
  - "concurrencyのcancel-in-progress、botのPRではLLMテストをskip、30分タイムアウト、費用上限の4段構え"
  - "本当の原因は「LLMを呼ぶテストをpushのたびに全部流す」運用を見直していなかったこと"
category: backend
sourceName: "Zenn（TimeTree）"
sourceUrl: "https://zenn.dev/timetree/articles/ci-llm-cost-weekend-loop"
publishedAt: "2026-12-15T07:00:00+09:00"
---
この記事は、カレンダーアプリ「TimeTree」のバックエンドエンジニアMerino（yana-gi）さんがZennに書いた実践レポートの紹介です。CI（コードを変えるたびに自動でテストを流す仕組み）の中でAIを呼ぶテストを動かしていたところ、思わぬループで高額な請求が発生した話と、その対策をまとめています。

## 何が起きたか

月曜の朝、SREチームの同僚から「開発用のGoogle Cloudプロジェクトで、Vertex AI（GoogleのAIサービス）の呼び出しが急増している」と連絡がありました。調べると、11月28日（土）〜29日（日）の約25時間に、依存ライブラリ更新ツール「Renovate」が作った脆弱性対応のPR 2本で、CIが合わせて1,586回動いていました。

筆者のチームはGoogleのADK（Agent Development Kit）でAIエージェントを開発しており、PRのCIではAIの出力をAIに採点させる「LLM as a judge」のテストも流していました。1回のCIでGeminiを104回呼ぶため、合計約16.5万回、約15万円になりました。年内半額キャンペーン中でなければ約31万円だったそうです。

## ループの仕組み

このリポジトリはPythonの依存をuvで管理しています。Renovateの脆弱性PRは、間接的な依存の場合`uv.lock`しか更新しないため、後で戻ってしまうことがあります。そこで、上がったバージョンを`pyproject.toml`の`constraint-dependencies`に固定するコミットを自動で積むワークフロー（固定Action）を入れていました。

ところが次の流れが約1分おきに繰り返されました。

1. RenovateがPRのブランチにpushする
2. 固定Actionが`pyproject.toml`に固定を書き足してpushする
3. Renovateが固定のコミットを消して作り直し、force-pushする
4. 1に戻る

脆弱性PRはRenovateのスケジュール設定に縛られないため、週末でも止まらず、pushのたびにCIが積み重なっていきました。

## 止血策（設定例つき）

- **ループの原因を取り除く**：固定Actionをrevert
- **古い実行を取り消す**：PRのCIに`concurrency`を設定し、`cancel-in-progress: true`を付ける。付けないと同時実行は1本になるだけで、走っている実行は最後まで続くため、LLMの呼び出しはほとんど減らない
- **botのPRではLLMテストをskip**：テストにマーカーを付ける方法は付け忘れが起きるため、LLMを呼ぶときに必ず通る`Gemini.generate_content_async`をpytestのfixtureで差し替え、呼ばれた時点でskipする。環境変数`SKIP_LLM_TESTS`は、PR作成者がbotのとき`true`にする。botのPRではGoogle Cloudの認証もしないので、すり抜けた呼び出しがあっても課金前に認証エラーで気づける
- **1回あたりの上限**：テストのジョブに30分のタイムアウト（既定は360分）
- **プロジェクト全体の天井**：Google Cloudの費用上限（spend cap）を設定し、超えるとVertex AIへのリクエストが403になるようにした

## 筆者の結論

筆者は、ループはきっかけにすぎず、本当の原因は「LLMを呼ぶテストもpushのたびに全部流す」状態を放置していたことだと振り返っています。普通のテストは何度流してもほぼ無料ですが、LLMの評価（Eval）は1回ごとにお金がかかり、結果も「全部通る」ではなく「どれだけ期待に近いか」を見るものです。そのため、ラベルを付けたPRだけで流す、レビュー後に1回だけ流す、重要度の低いものは1日1回にする、といった別の運用を検討中だとしています。
