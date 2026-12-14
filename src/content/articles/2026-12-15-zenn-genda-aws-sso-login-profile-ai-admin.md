---
title: "【実践】「aws sso loginでprofileを絞れば安全」は誤解だった　AIにAWS CLIを使わせるときの落とし穴"
summary: "GENDAのエンジニアがZennで、AIにAWS CLIを使わせる際の思い込みを検証しています。読み取り専用のプロファイルでログインしても、同じSSOセッションを使う管理者用プロファイルでコマンドが通ってしまうことを示し、Claude CodeとCodexでの対策例を紹介しています。"
points:
  - "aws sso loginのトークンは「プロファイル単位」ではなく「SSOセッション単位」で共有される"
  - "botocoreの開発者コメントから、再ログインを避けるための意図的な仕様と読み取れる"
  - "結論は「adminプロファイルでの実行を一律禁止」、Claude Codeならsettings.jsonのdenyで設定"
category: backend
sourceName: "Zenn（GENDA）"
sourceUrl: "https://zenn.dev/genda_jp/articles/62d965b8a9fc1c"
publishedAt: "2026-12-15T06:40:00+09:00"
---
この記事は、GENDAのエンジニアがZennに書いた実践レポートの紹介です。AWSをコマンドで操作する「AWS CLI」と、会社のアカウントでまとめてログインする仕組み「IAM Identity Center（SSO）」を、AIコーディングツールと一緒に使うときの落とし穴を手元で検証しています。

## よくある思い込み

`~/.aws/config`に、同じAWSアカウントの「読み取り専用（ReadOnly）」と「管理者（Administrator）」の2つのプロファイル（接続設定）を書き、どちらも同じ`sso_session`を参照しているとします。筆者は、次のように読み取り専用でログインすれば、そのプロファイルでしかコマンドを実行できないと思っていました。

```bash
aws sso login --profile hoge-prod-readonly
aws {任意のコマンド} --profile hoge-prod-readonly
```

そのため、AIにAWS CLIを使わせるときは「`aws sso login`だけは人間が実行する」と制限すれば、管理者権限で動くことは防げると考えていたそうです。ところが、AIに指摘されて、それが狙いどおりに働かないと気づきました。

## 手元で試す方法

筆者は、`sso_session`が同じプロファイルを2つ用意して試すよう勧めています（2026年12月11日時点のmacOS向けAWS CLI 2.43.7での挙動）。

1. `aws sso login --profile xxx-readonly`でログインする
2. `aws sts get-caller-identity --profile xxx-readonly`を実行すると、ReadOnlyのロールが返る
3. 追加のログインをせずに`aws sts get-caller-identity --profile xxx-admin`を実行すると、Administratorのロールで実行できてしまう

## なぜそうなるのか

`aws sso login`は、SSOのアクセストークンを取ってキャッシュするコマンドです。`--profile`は「どのSSOセッションでログインするか」を選ぶために使われ、同じセッションを参照するプロファイルはトークンを共有します。実際の操作時には、指定したプロファイルのアカウントIDとロール名を使って、そのトークンから一時的な認証情報を取ります。つまり「プロファイルにログインしたつもりが、SSOセッション全体にログインしていた」わけです。ただし、自分に割り当てられていないロールが使えるようになるわけではありません。

公式ドキュメントに仕様と明記された箇所は見つからなかったものの、botocore（AWS CLIの土台のライブラリ）のIssueで、2022年に「アカウントIDとロール名の組み合わせごとに再ログインさせないための設計」とするコメントがあり、意図した挙動だと読み取れるとしています。

## 筆者の対策

結論は「adminプロファイルでの実行を一律禁止する」です。書き込み系の操作はAIに実行させず、コマンドを組み立てるところまで任せて、実行は人間が行う形にしたところ、かえって安心してAIを使えるようになったといいます。

Claude Codeでは`settings.json`の`permissions.deny`に、`Bash(*aws*--profile*-admin*)`、`Bash(*AWS_PROFILE=*-admin*)`、`Bash(*aws sso get-role-credentials*)`のようなルールを書いています。リソース名に「admin」を含むコマンドまで止めてしまう誤検知はあるものの、まれなので手で実行すればよいと割り切っています。Codexでは同じ書き方ができないため、実行時のHook（フック）でチェックする方法を取ったそうです。
