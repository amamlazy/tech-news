---
title: "【試してみた】GitHub ActionsからPATもPrivate Keyも追い出す　KMSで署名する「GATES」の設計"
summary: "GitHub Actionsで他のリポジトリを触るために使うPATやGitHub Appの秘密鍵は、漏れると被害が大きい「長命な鍵」です。tmknom氏が、AWSのLambdaとKMSを使い、ワークフローに秘密鍵を一切渡さずにGitHub Appのトークンを発行するツール「GATES」を作り、その仕組みと設計の考え方をZennで紹介しました。"
points:
  - "Organization Secretsで秘密鍵を共有すると、ワークフローを書き換えられる人なら持ち出せてしまう"
  - "GitHub OIDCで身元を証明し、署名はKMSに任せて、Lambdaすら秘密鍵の平文を見ない"
  - "公開HTTPエンドポイントを作らずLambda Invoke API限定にし、認証・認可をAWSに任せた"
category: backend
sourceName: "Zenn"
sourceUrl: "https://zenn.dev/tmknom/articles/github-app-token-exchange-system"
publishedAt: "2026-11-30T06:00:00+09:00"
---
GitHub Actionsは、GitHub上でテストやデプロイを自動で動かす仕組みです。標準のGITHUB_TOKENでは権限が足りないとき、PAT（個人用アクセストークン）やGitHub App Token（GitHub Appとして発行する短時間だけ有効なトークン）を使います。この記事は、tmknom氏がZennに書いた、自作ツール「GATES」の設計レポートの要約です。

## 何が問題なのか

GitHub App TokenはPATよりだいぶ安全ですが、トークンを発行するにはGitHub Appの「Private Key（秘密鍵）」をワークフローに渡す必要があります。これは長く使い続ける鍵です。

複数のリポジトリで使い始めると管理が面倒になり、Organization Secrets（組織全体で共有できる秘密情報）で共有するのがよくあるパターンです。しかしそうすると、ワークフローを書き換えられる人なら比較的簡単に秘密鍵を外へ持ち出せてしまいます。著者は「短命な鍵を使うために、長命な鍵が漏れるリスクを消せない」と表現しています。

## GATESの仕組み

GATES（GitHub App Token Exchange System）は、AWS LambdaとAWS KMS（鍵を安全に保管し、暗号化や署名をしてくれるサービス）を使い、ワークフローから秘密鍵を一切参照せずにGitHub App Tokenを発行します。著者は「キーレス」を3段階で徹底しています。

1. **AWS認証のキーレス**：GitHub OIDC（ワークフローの身元を証明するJWTを発行する仕組み）で、AWS STSから一時的な認証情報をもらい、Lambdaを呼び出す
2. **GATES自身の認証のキーレス**：Lambdaの中でもOIDCのJWTを検証し、呼び出し元のリポジトリを特定したうえで、発行対象と権限を判断する
3. **署名のキーレス**：GitHub App JWTの署名はKMSに任せる。KMSに取り込んだ秘密鍵は管理者でも取り出せず、Lambdaすら平文を見ない

ワークフロー側は、専用のアクションに対象リポジトリ（例：`example-owner/target-repo`）と権限（例：`contents:read`）、Lambdaの接続情報を渡すだけで、出てきたトークンを `gh api` などで使えます。`permissions` には `id-token: write` が必要です。

## 設計でこだわった点

- **KMSは鍵を取り出さずに署名できる**：当初はSecrets Managerに鍵を置く予定だったが、KMSが非対称鍵での署名に対応し、GitHub Appの秘密鍵も取り込めると分かった。取り込んだら手元の鍵ファイルはすぐ捨てる。ワークフローには `kms:Sign` を許可せず、署名はLambdaからだけ行う
- **あえてAWSの認証を通す**：独自のHTTPエンドポイントを作ると、認証や攻撃対策を自分で考える必要がある。生成AIはAPI Gateway前提の重い設計を出してきたが却下し、Lambda Invoke API経由に限定して認証・認可をAWSに任せた
- **汎用性より絞り込み**：GitHub ActionsとAWSに特化し、Lambda1つにGitHub App1つ、権限もRepository permissionsに絞った。考えることを減らすための割り切り

## 現場で見るところ

「秘密鍵をSecretsに入れて共有」は手軽ですが、漏れたときの影響範囲が広がります。GATESをそのまま使わなくても、「長命な鍵をワークフローに渡さない」「署名は鍵を取り出せない場所に任せる」という考え方は、CI/CDのセキュリティを見直すときの良い指針になります。
