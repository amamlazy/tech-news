---
title: "【やってみた】Cloudflareの既存設定をTerraformに取り込み、DMARCとDKIMまで設定した記録　msrwさんのハンズオン記事"
summary: "msrwさんが、管理画面で設定していたCloudflareの3つのドメイン、125個の設定を、既存の設定を変えずにTerraformへ取り込んだ手順を公開しています。続けてメールの送信元を確かめるDMARCとDKIMも設定し、途中でドメインの登録期限切れに気づいた経験も紹介しています。"
points:
  - "コードの生成と検証はClaude Codeに任せ、terraform applyと管理画面の操作は自分で行った"
  - "Claudeに渡したCloudflareのAPIトークンは読み取り専用にし、変更できるトークンはHCP Terraformにだけ登録した"
  - "取り込み前にplanで「125 to import, 0 to add, 0 to change, 0 to destroy」を確認した"
  - "CloudflareのAPIでは登録済みに見えたレコードが外部から引けず、ドメインの登録期限切れが判明した"
category: backend
sourceName: "Zenn"
sourceUrl: "https://zenn.dev/m45r40w/articles/cloudflare-terraform-import-dmarc-dkim"
publishedAt: "2026-12-29T07:58:00+09:00"
---

「Cloudflare」は、ドメインの管理やDNS（ドメイン名とサーバーの対応付け）などを提供するサービスです。「Terraform」は、クラウドなどの設定をコードで書いて管理するツール（Infrastructure as Code）です。「DMARC」と「DKIM」は、メールが本当にそのドメインから送られたかを受信側が確かめるための仕組みです。この記事は、msrwさんによるハンズオン記事（実際に手を動かした記録）の要約です。

## 作業の分担

著者は、管理画面で管理していたCloudflareの設定をTerraformに取り込み、続けてDMARCとDKIMを追加しました。コードの生成と検証はClaude Code（クラウド環境）に任せ、terraform applyと管理画面の操作は自分で行っています。

Claudeに渡したCloudflareのAPIトークンは読み取り専用です。設定を変更できるトークンはHCP Terraform（Terraformの状態を保存するクラウドサービス）にだけ登録し、Claudeからは変更できないようにしました。

## 取り込みの流れ

1. 読み取り専用のAPIトークンを作る：Cloudflareの管理画面で、テンプレート「Read All Resources」を選び、対象を取り込みたいアカウントとゾーン（ドメイン単位の管理範囲）に絞りました。最初に保存した値は形式不正で拒否されたため、作り直しています。
2. 現在の設定を棚卸しする：APIで使っている機能を調べ、Cloudflare公式の「cf-terraforming」でゾーン単位のリソース65種類を3ゾーン分書き出しました。
3. Terraformのコードを生成する：cf-terraformingの出力は読みにくいため、ClaudeがPythonスクリプトで、ゾーン共通のリソースをfor_eachでまとめ、すべてのリソースにimportブロック（既存の設定を取り込むための記述）を付ける形に組み直しました。
4. stateをHCP Terraformに置く：コードは非公開のGitHubリポジトリに置きました。
5. 取り込みを実行する：planの結果が「125 to import, 0 to add, 0 to change, 0 to destroy」であることを確認してからapplyしました。

取り込んだ125リソースの内訳は、DNSレコード26件、ゾーン設定84件（28項目×3ゾーン）、ゾーン本体やDNSSECなど15件です。無効のままの機能や一時的な設定などは対象から外しています。取り込み後はimportブロックが不要になるため削除し、以降の設定変更はコード側で行う運用にしました。

## DMARCとDKIMの追加

メールを使うドメインにはSPFレコードがありましたが、DMARCレコードはなかったため、まず監視だけを行う「p=none」で追加しました。レポートの受信先には、無料で使えるCloudflareのDMARC Managementを選び、メールアドレスをDNSに公開せずに済むようにしています。DMARC Managementの有効化だけは対応するリソースが見当たらず手作業で、applyを先に行いました。

DKIMは、Google Workspaceの管理コンソールでドメインごとに2048ビットの鍵を生成しました。DNSのTXTレコードは1つの文字列が255文字までなので、コード側で鍵を分割しています。反映後は、登録された値が元の鍵と一致するかをスクリプトで確かめ、その後に管理コンソールで認証を開始しました。

## ドメインの期限切れに気づく

片方のドメインでは、認証の開始時に「メール認証を照合できませんでした」というエラーになりました。外部のDNSサーバーから調べると「DNS名がありません」となり、CloudflareのAPIでは登録済みに見えるレコードが、外部からは引けない状態でした。調べると、このドメインは登録の期限が切れていました。それでもCloudflareのゾーンはactiveのままで、terraform applyもAPIでの読み取りも成功していたため、DNSの設定だけを見ていても気づけなかったといいます。著者は、DNSの設定が正しいのに外部から引けない場合は、ドメインの登録期限も確認するとよいと書いています。

もう一方のドメインから外部のGmailへテストメールを送ると、SPF、DKIM、DMARCはすべてPASSでした。

## Claude Codeに任せるときの注意点

著者は、棚卸しやimportブロックの作成を任せられたのは助かったとしつつ、次の注意点を挙げています。

- 画面の手順は古い場合があるため、公式ドキュメントで確認し直してもらう
- 渡すトークンは読み取り専用にし、applyは自分で実行する
- planの件数と対象のリソース名は、applyの前に毎回自分で確認する
- 登録内容の照合はCloudflareのAPIだけで済ませず、外部のDNSサーバーからも引けるかを確認する
