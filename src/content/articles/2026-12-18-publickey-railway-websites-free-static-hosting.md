---
title: "Publickey：Railwayが静的Webサイトのホスティングを無料で提供　新サービス「Railway Websites」"
summary: "Webアプリのホスティングサービス「Railway」が、静的なWebサイトを無料で公開できる新サービス「Railway Websites」を発表したとPublickeyが伝えました。世界28拠点のCDNで配信し、APIやデータベースなどと同じプロジェクトで育てていけるとしています。"
points:
  - "HTML/CSS/JavaScriptの静的サイトを、帯域やリクエスト数に関係なく無料で公開できる"
  - "Vite、Astro、Next.jsなどでのビルドにも対応し、静的かサーバー処理ありかで配信方法を自動で判断"
  - "RustとWebAssemblyで自前のCDNを構築したことが、無料で提供できる理由とされる"
category: frontend
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/webrailwayweb.html"
publishedAt: "2026-12-18T07:05:00+09:00"
---
Railwayは、作ったWebアプリをインターネット上に置いて公開できる「ホスティングサービス」（アプリを動かすサーバーを貸してくれるサービス）を提供している会社です。今回の新サービス「Railway Websites」は、そのRailwayが、HTMLなどで作った「静的Webサイト」（アクセスのたびにサーバーで処理をせず、あらかじめ用意したファイルをそのまま返すサイト）を無料で公開できるようにするものです。

## 何ができるのか

Publickeyによると、Railway WebsitesにHTML/CSS/JavaScriptのファイルをデプロイ（配置して公開）すると、RailwayのCDN（世界各地に置いたサーバーから近い場所へ配信する仕組み）を通じて、帯域幅やリクエスト数に関係なく無料でサイトを公開できます。

扱えるのは、GitHubのリポジトリにある静的ファイルだけではありません。Vite、Astro、Next.js、React Router、SvelteKit、Angularなど、Railwayが対応するフレームワークでビルドした結果も対象です。Railwayはビルド結果を解析し、静的サイトならCDN経由で配信し、サーバー側で動くコードがあれば動的サイトとしてデプロイします。動的サイトでは、計算処理（コンピュート）を実行したときだけ料金がかかります。

## なぜ無料にできるのか

Railwayは、世界28拠点のエッジネットワークに設置したベアメタルサーバー（仮想化せず1台を丸ごと使う物理サーバー）の上に、RustとWebAssembly（さまざまな言語のプログラムを高速に動かすための仕組み）を使ってCDNを構築しました。外部の事業者に頼らず、送信料金を払う必要もないことが、無料で提供できる理由だと説明しています。

このCDNはDDoS対策（大量のアクセスを送りつけてサービスを止める攻撃への備え）を常に働かせており、急に大量のアクセスがあっても、サイトのサーバーに届く前にCDN側で対処するとしています。また、ポスト量子暗号（将来の量子コンピューターでも破られにくい暗号）に対応したTLS（通信を暗号化する仕組み）を標準で提供します。

## 位置づけ

Publickeyは、VercelやCloudflareがすでに似たサービスを提供しているとし、Railway Websitesはそうした大手を追いかけるために投入される新サービスだと見ています。
