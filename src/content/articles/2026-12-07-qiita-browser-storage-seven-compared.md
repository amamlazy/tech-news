---
title: "【やってみた】ブラウザのデータ保存先7種を実験で比較　XSSに強いのはHttpOnly Cookieとchrome.storageだけ　Qiita"
summary: "Qiitaの投稿者が、localStorageやIndexedDB、Cookieなどブラウザの7種類の保存先を、Chrome・Edge・Safariで「XSS耐性・容量・暗号化・消去リスク」の4つの軸から実験で比べました。結論は「どれが安全かは何から守りたいかで変わる」で、データの種類ごとの置き場所の目安も示しています。"
points:
  - "ページ内で他人のスクリプトが動くと、ページの保存先6種はどれも読まれた。暗号化して置いても復号された"
  - "PC上のファイルでは、localStorageやIndexedDBの中身は平文。暗号化されていたのはCookieの値だけ"
  - "認証トークンはHttpOnly Cookie、大きなデータはIndexedDBかOPFS、鍵や秘密はブラウザに置かない"
category: frontend
sourceName: "Qiita"
sourceUrl: "https://qiita.com/songchong/items/b535cffe00b67e9cf65f"
publishedAt: "2026-12-07T04:50:00+09:00"
---
この記事は、Qiitaに投稿された実験レポートの紹介です。Webアプリやブラウザ拡張機能を作ると、ログイン状態や設定などのデータを「ブラウザのどこに保存するか」を決める場面があります。XSS（クロスサイトスクリプティング）は、攻撃者のスクリプトを他人のページの中で動かす攻撃のことです。

## 比べた7種の保存先

- localStorage・sessionStorage：文字列を保存する。sessionStorageはタブを閉じると消える
- IndexedDB：大量のデータを構造のまま保存できるデータベース
- Cookie：サーバーへ自動で送られる小さな文字列。HttpOnly属性を付けるとスクリプトから読めなくなる
- Cache Storage：通信の応答を保存する
- OPFS（オリジンプライベートファイルシステム）：ページ専用のファイル置き場
- chrome.storage：Chrome拡張機能だけが使う保存先

実験はChrome 156、Edge 156、Safari 26.6.2で各3回行いました（Firefoxとスマートフォンは対象外）。

## 結果1：XSSにはほとんど無力

XSSに見立てたスクリプトを1本入り込ませると、localStorage、sessionStorage、IndexedDB、Cache Storage、OPFS、通常のCookieは、すべて中身を読まれました。HttpOnlyのCookieは値こそ読まれませんでしたが、そのCookie付きのリクエストは送られてしまいました。読まれなかったのは、ページのスクリプトから呼べないchrome.storageだけです。

エクスポートできない設定の鍵で暗号化してIndexedDBに置いても、他人のスクリプトはページと同じ呼び出しで復号できました。

## 結果2：容量は桁違い

- Cookie：1本あたり約4KB
- localStorage・sessionStorage：約5MiB。ただし日本語の全角文字はSafariだけ半分の約260万文字
- IndexedDB・Cache Storage・OPFS：ChromeとEdgeで約10GiB

## 結果3：PCのファイルでは平文

ブラウザを閉じたあとプロファイルのファイルを調べると、localStorage、IndexedDBなどの中身は書いた文字列がそのまま見つかりました。暗号化されていたのはCookieの値だけで、chrome.storageのsessionはディスクに書かれていませんでした。

## 結果4：断りなく消えることがある

拡張機能から閲覧データを削除すると、chrome.storage以外は消えました。ブラウザは容量が足りないときなどにも、利用者に断らずデータを消すことがあります。

## データの種類ごとの置き場所

| データ | 置き場 |
| --- | --- |
| 認証トークン（セッションIDなど） | HttpOnlyを付けたCookie（ただしXSS対策が先） |
| 画面の設定など読まれても困らないもの | localStorage |
| 大きなデータ | IndexedDBかOPFS（正本はサーバーに） |
| 鍵や読まれて困るもの | ブラウザには置かない |
| 拡張機能の機密データ | chrome.storageのsession |

## 読みどころ

「保存先を変えればXSSから守れる」と考えがちですが、実験では保存先の工夫ではほぼ守れないことがはっきり示されています。筆者のまとめどおり、XSSは保存先の外（Content Security Policyなど）で防ぎ、PCのファイルは読まれる前提で考え、消えても取り直せる作りにする、という3つを分けて考えるのが実務的です。日本語をlocalStorageに入れる場合は、Safariの容量に備えて`setItem`をtry/catchで囲むという細かな注意も役に立ちます。
