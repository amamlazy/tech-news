---
title: "GitHub Actions、公開リポジトリーで「pull_request_target」を12月2日から既定でブロック　フォークからのPRで秘密情報が漏れる危険に対処"
summary: "GitHubは、公開リポジトリーでpull_request_targetをきっかけに動くGitHub Actionsのワークフローを、2026年12月2日から既定でブロックし始めました。フォークからのプルリクエストの怪しいコードが、元のリポジトリーの秘密情報にアクセスできてしまう危険を防ぐためです。"
points:
  - "許可するイベントポリシーを明示的に設定していない、影響を受ける公開リポジトリーが対象"
  - "プライベート・内部リポジトリーは対象外。すでに設定したイベントポリシーはそのまま有効"
  - "Policy insightsでブロックされた実行を確認し、可能ならpull_requestなど安全なイベントに切り替える"
category: backend
sourceName: "GitHub Changelog"
sourceUrl: "https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/"
publishedAt: "2026-12-03T06:25:00+09:00"
---
GitHub Actionsは、GitHub上でテストやビルドなどを自動で動かす仕組みです。pull_request_targetは、外部の人が出したプルリクエスト（変更の提案、PR）をきっかけにワークフローを動かすための設定の一つで、便利な反面、使い方を誤ると危険なことで知られていました。

## 何が変わったか

GitHub Changelogによると、2026年12月2日から、影響を受ける公開リポジトリーでは、該当するGitHub Actionsのイベントポリシーで明示的に許可していない限り、pull_request_targetで動くワークフローが既定でブロックされます。11月2日に予告していた変更で、開始日は変わっていません。

## なぜ危ないのか

pull_request_targetで動くワークフローは、元のリポジトリー（ベースリポジトリー）の権限で動き、その秘密情報（シークレット、APIキーなど）にアクセスできます。そこでフォーク（他人がコピーしたリポジトリー）から来た信頼できないコードを実行すると、秘密情報が漏れたり、ビルドの仕組みが乗っ取られたりするおそれがあります。

## 対象と対応

- 対象はGitHub Free、GitHub Team、GitHub Enterprise Cloudの、影響を受ける公開リポジトリー
- プライベートと内部のリポジトリーは対象外。すでに設定済みのイベントポリシーはそのまま適用される
- フォークからのPRに反応するワークフローを管理している人は、Policy insightsでブロックされた実行がないか確認する
- 可能なら、pull_requestのような安全なイベントに切り替える
- どうしてもpull_request_targetが必要なら、ワークフローのファイル単位で許可するポリシーを作る。ただし、PRのコードを秘密情報にアクセスできる状態で実行しないと確認してから

## 現場で見るところ

オープンソースのプロジェクトで「外部のPRでワークフローが急に動かなくなった」場合は、この変更が原因の可能性があります。単に許可して元に戻すのではなく、そもそもそのワークフローが本当にpull_request_targetを必要とするのかを見直すよい機会です。
