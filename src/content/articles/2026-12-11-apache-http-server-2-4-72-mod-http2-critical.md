---
title: "「Apache HTTP Server 2.4.72」公開　HTTP/2モジュールに深刻度「Critical」のリモートコード実行の脆弱性など14件を修正"
summary: "Apache Software Foundationが、Webサーバー「Apache HTTP Server」の2.4.72を公開し、14件の脆弱性を修正しました。HTTP/2を有効にし、接続元のアドレスを逆引きする設定のサーバーでは、外部からコードを実行される恐れがある深刻な問題が含まれています。"
points:
  - "Critical 1件、Important 4件、Moderate 4件、Low 5件の計14件を修正"
  - "Criticalの「CVE-2026-137827」はv2.4.17〜2.4.71が対象。HTTP/2有効かつ逆引きを使う構成に限る"
  - "GitHubで公開されている「mod_http2」もすべてのリリースが影響。2.4.72への更新が推奨"
category: backend
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/news/2163433.html"
publishedAt: "2026-12-11T07:40:00+09:00"
---
「Apache HTTP Server」は、Webサイトを配信するためのWebサーバーソフトとして長く広く使われているオープンソースソフトです。その最新版2.4.72が12月9日（協定世界時）に公開され、14件の脆弱性が修正されたと窓の杜が報じました。

## いちばん注意したい脆弱性

深刻度が4段階で最も高い「Critical」とされたのは「CVE-2026-137827」です。HTTP/2（Webの新しめの通信方式）を扱うモジュール「mod_http2」の同期処理に不備があり、外部から子プロセスをクラッシュさせたり、コードを実行させたりできる恐れがあります。

- 影響を受けるのはv2.4.17からv2.4.71まで
- ただし、HTTP/2を有効にしていて、かつ「Require host」や「HostnameLookups On」のようにクライアントのIPアドレスからホスト名を調べる（逆引きする）設定のサーバーに限られる
- GitHubで公開されている単体の「mod_http2」も、すべてのリリースが影響を受ける

## そのほかの修正

深刻度の内訳は、Criticalが1件、Importantが4件、Moderateが4件、Lowが5件です。Importantには、mod_sslの解放済みメモリの利用（use after free）や、mod_http2のNULLポインター参照、ストリーム設定時のアサーションの問題が含まれます。ほかにも、HTTP/2でのロケーションごとの認証のすり抜け（Moderate）や、htcachecleanの権限昇格（Low）などが修正されています。

## やること

ASFは、旧版を使っている利用者に2.4.72への更新を勧めています。すぐに更新できない場合は、自分のサーバーでHTTP/2と逆引き（HostnameLookupsやRequire host）を併用していないかをまず確認しておくとよいでしょう。Linuxディストリビューションのパッケージで入れている場合は、各ディストリビューションの更新情報もあわせて確認してください。
