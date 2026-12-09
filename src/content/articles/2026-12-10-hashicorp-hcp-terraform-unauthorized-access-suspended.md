---
title: "HashiCorp、「HCP Terraform」でも不正アクセスを確認しサービスを停止　CI侵害の調査続報"
summary: "HashiCorpは12月9日、CIシステムへの侵害に関する調査の続報で、クラウド版の「HCP Terraform」環境でも不正アクセスを確認し、封じ込めのためサービスを停止したと発表しました。自社運用版のVaultやTerraformなどは影響を受けないとしています。"
points:
  - "HCP Terraform（旧Terraform Cloud）で不正アクセスを確認し、サービスを停止"
  - "自社運用版のVault・Terraform・Packerなどは対象外で、公開リリースの改ざんは見つかっていない"
  - "依存のピン留めや自動アップグレードの一時停止などの推奨策は継続"
category: backend
sourceName: "HashiCorp"
sourceUrl: "https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844"
publishedAt: "2026-12-10T07:50:00+09:00"
---
HashiCorp（現在はIBM傘下）は、インフラをコードで管理するツール「Terraform」や秘密情報管理の「Vault」を開発する会社です。12月5日に見つかったCI（ソースコードのビルドやテストを自動で回す仕組み）への侵害について調査を続けており、12月9日付で新たな続報を出しました。

## 何が起きたか

12月9日16時13分（UTC、日本時間10日1時13分）の更新で、HashiCorpは「HCP Terraform」環境（以前のTerraform Cloud、Terraform SaaS）の中で不正アクセスを確認したと発表しました。対応手順に沿って調査を進めており、封じ込めのために**HCP Terraformのサービスを停止**する措置もとったとしています。

一方で、Vault、Terraform、Packer、Boundary、Consul、Nomadといった自社運用・オンプレミス向け製品はこの不正アクセスの影響を受けず、範囲外だと説明しています。

## これまでに確認されたこと

- releases.hashicorp.comとIBM Passport Advantageで配布しているVault、Terraformなどのリリースは本物であることを確認した
- HashiCorpが管理・公開しているTerraformプロバイダー（AWS、Azure、GCP向けを含む）とVaultプラグインもリリースの整合性を確認した
- 12月8日の更新では、署名鍵「Signore1」が盗まれた証拠はなく、12月4〜8日に不正なリリース署名もなかったとしていた
- HashiCorpが管理していないサードパーティー製やコミュニティ製のプロバイダーは、同社のCIや署名の仕組みを使っていないため対象外

## 利用者がすること

HashiCorpは、調査が続く間は次の予防策を続けるよう求めています。

- 公表済みの侵害の痕跡（IoC）も含め、関連するアクティビティログに不審な動きがないか確認する
- Terraformの依存ロックファイルで依存をピン留め（バージョンを固定）する
- Terraformプロバイダーは、Terraform Registryなど公式の配布経路から取得する
- 調査が終わるまで、Terraformやプロバイダーなどの自動アップグレードを一時的に避ける

HCP Terraformの再開については、定期的に状況を知らせるとしています。HCP Terraformでパイプラインを回しているチームは、公式の更新を追いながら代替の実行手段も確認しておくと安心です。
