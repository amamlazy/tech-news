---
title: "Kubernetes上で仮想マシンを動かす「KubeVirt」がCNCF卒業プロジェクトに　GPU割り当てや機密VMの強化も継続"
summary: "コンテナー管理の仕組みKubernetesの上で、仮想マシンもコンテナーと同じように扱えるオープンソース「KubeVirt」が、十分に成熟したとしてCNCFの卒業プロジェクトになったとPublickeyが報じました。コンテナー化できない既存のアプリも含めて、Kubernetesでまとめて管理できるようにするソフトウェアです。"
points:
  - "既存の仮想マシンをそのままKubernetes環境へ移す機能を備える"
  - "最新版1.9では、GPUの割り当て機能がベータ版に"
  - "暗号化したまま処理する機密VMは、AMD SEVでベータ、Intel TDXでアルファ"
category: backend
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/kuberneteskubevirtcncfgpu.html"
publishedAt: "2026-12-08T05:30:00+09:00"
---
Kubernetes（クバネティス）は、たくさんのコンテナー（アプリを動作環境ごと箱詰めしたもの）をまとめて動かし管理するための仕組みです。CNCF（Cloud Native Computing Foundation）は、Kubernetesなどのオープンソースを支える団体で、「卒業」はプロジェクトが本番で安心して使える成熟度に達したと認められた段階を指します。

## 何が発表されたか

Publickeyによると、CNCFは、Kubernetes上で仮想マシンをコンテナーと同じように扱える「KubeVirt」が卒業プロジェクトになったと発表しました。CNCFは「仮想マシンとコンテナーの橋渡しを始めて10年、仮想マシン、コンテナー、AI向けの高速化基盤をまとめて扱える、本番対応の管理の仕組みになった」と説明しています。

## なぜ必要なのか

現実には、すべてのアプリをコンテナー化できるわけではありません。その場合、従来の仮想マシンの環境とKubernetesのコンテナー環境が並んで存在し、管理や運用が複雑になります。KubeVirtは、仮想マシンもKubernetesの上で動かすことで、両方を1か所で管理できるようにします。

- 既存の仮想マシンを、そのままKubernetes環境へ移行できる
- 移行後は、デプロイ、スケジューリング（どこで動かすかの割り振り）、監視、アラート、監査などを、Kubernetes対応のツールでコンテナーと同じように行える

## 今後の強化点

最新版のKubeVirt 1.9では、Kubernetesの「Dynamic Resource Allocation」を通じてGPUを割り当てる機能がベータ版になりました。データを暗号化したまま処理する「機密VM」は、AMD SEVでベータ版、Intel TDXでアルファ版、Arm CCAで開発中です。

## 現場で見るところ

仮想化ソフトのライセンス費用の見直しをきっかけに、仮想マシンの移行先を探している企業は少なくありません。すでにKubernetesを運用しているなら、古いアプリは仮想マシンのまま同じ基盤に載せるという選択肢が、卒業によってより現実的になりました。
