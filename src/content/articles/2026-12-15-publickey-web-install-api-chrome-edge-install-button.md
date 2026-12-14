---
title: "Webサイトに「インストール」ボタンを置ける「Web Install API」、Chrome/Edgeで利用可能に　HTMLに要素を書くだけ"
summary: "WebサイトやWebアプリを、ボタン1つで単体のアプリとしてパソコンやスマホに入れられる「Web Install API」が、11月中旬リリースのChromeとEdgeで使えるようになりました。Publickeyが仕組みと実装方法を解説しています。"
points:
  - "サイトの画面内に、自分自身をアプリとしてインストールするボタンを設置できる"
  - "最も簡単な実装はHTMLに＜install＞要素を書くだけ、細かく制御するならnavigator.install()"
  - "現時点ではChromium系ブラウザのみ対応で、FirefoxとSafariは未対応"
category: frontend
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/webweb_install_apichromeedge.html"
publishedAt: "2026-12-15T07:40:00+09:00"
---
Webサイトを、スマホやパソコンのアプリのように単体で起動できるようにする技術を「PWA」（Progressive Web Apps）と呼びます。今回の「Web Install API」は、そのPWAをサイトの中に置いたボタンからインストールできるようにする、ブラウザの新しい機能です。

## これまでの課題

Publickeyによると、PWAという技術は以前からありましたが、WindowsやmacOS、iOS、AndroidなどのOSにどうインストールするかという標準的な手順は事実上なく、ブラウザごとの実装に頼っていました。利用者がブラウザのメニューを探してインストールする必要があったわけです。

## 何ができるようになったか

11月中旬にリリースされたGoogle ChromeとMicrosoft Edge（およびChromium派生の主要ブラウザ）に、Web Install APIが実装されました。これを使うと、Webサイトの画面の中に「このサイトをアプリとしてインストールする」ボタンを置けます。Microsoftはデモ用の音楽プレイヤーで、画面内にインストールボタンを表示する例を用意しています。

自分のサイトだけでなく、アプリストアのような別のサイトから、指定したWebアプリのインストールを始めさせることもできます。ストアやアプリ紹介サイトで、ネイティブアプリ（OS向けに作られた通常のアプリ）とWebアプリを並べて紹介し、同じようにインストールへ進ませる使い方が簡単になります。

## 実装方法

- **いちばん簡単な方法**：HTMLの中に＜install＞要素を書くだけ
- **細かく制御したい場合**：JavaScriptの`navigator.install()`を使い、インストールの流れを自分で組み立てる

インストールされたWebアプリは、これまでのPWAと同じく、アドレスバーなどを省いたブラウザが、手元に保存（キャッシュ）されたHTMLやJavaScriptを読み込んで起動する仕組みです。

## 注意点

Web Install APIは現時点でChromeやEdgeなどChromium系ブラウザでのみ使え、FirefoxとSafariは対応していません。実際に導入する場合は、対応していないブラウザでボタンをどう扱うか（非表示にする、従来の案内を出すなど）を考えておく必要がありそうです。
