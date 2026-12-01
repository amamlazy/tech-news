---
title: "【やってみた】個人アプリをwingetとHomebrewで配る手順と落とし穴　Homebrewは即日、wingetは承認待ち1カ月超　Qiita"
summary: "Tauri製の個人デスクトップアプリを、macOSはHomebrew、Windowsはwingetでインストールできるようにした実践記です。Homebrewは自分のtapに置けば審査なしですぐ配れる一方、wingetは新規パッケージの承認待ちが1カ月以上続いており、マニフェストは実機で試してから出すべきだとまとめています。"
points:
  - "Homebrewは自分のtapにcaskを置き、auto_updates trueでアプリ自身の自動更新とぶつからないようにする"
  - "caskの更新はリリースのワークフローから。tapだけに書き込めるデプロイキーを使うと漏れても被害が小さい"
  - "wingetはwinget install --manifestで実機確認を。レビューの指摘どおりに直すと動かなくなる場面もあった"
category: frontend
sourceName: "Qiita（sugumura）"
sourceUrl: "https://qiita.com/sugumura/items/d14850d63e3eea51e4b9"
publishedAt: "2026-12-02T06:30:00+09:00"
---
これは、Qiitaに投稿されたsugumura氏のハンズオン（実践）レポートです。HomebrewはmacOS用、wingetはWindows用の「パッケージマネージャー」で、コマンド1つでアプリをインストールしたり更新したりできる仕組みです。筆者は、Tauri（Webの技術でデスクトップアプリを作るフレームワーク）で作った個人アプリ「Irori Desk」を、両方で配れるようにしました。

## Homebrew：自分のtapならその日から配れる

Homebrewでアプリを配るには、公式のリポジトリ（homebrew-cask）に入れてもらう方法と、自分のリポジトリ（tap）に置く方法があります。公式に入るにはGitHubのスター数などの知名度の基準があるため、筆者は「homebrew-」で始まる名前のリポジトリ（sugumura/homebrew-tap）を作り、そこにcask（アプリの定義ファイル）を置きました。審査はなく、利用者は次のコマンドで入れられます。

```sh
brew install --cask sugumura/tap/irori-desk
```

caskで気をつけた点は3つです。

- auto_updates true：アプリが自分で更新するので、brew upgradeでは更新しないようにして、二重の更新を防ぐ
- urlに #{version} を使い、バージョンを上げるときはversionとsha256の2行だけ書き換えれば済むようにする
- zap：brew uninstall --zapで消す設定やキャッシュのフォルダを並べておく

## caskの更新を自動にする

1.0.0を出したときにcaskの更新を忘れたため、リリース用のGitHub Actionsの最後で、.dmgをダウンロードしてSHA-256を計算し、tapのリポジトリを書き換えてpushするようにしました。

ワークフローに最初からあるGITHUB_TOKENは自分のリポジトリにしか書き込めないため、ssh-keygenで鍵を作り、tapのリポジトリだけに書き込める「デプロイキー」として登録しています。個人のアクセストークンより、漏れたときの被害を小さくできます。「-」が入ったタグ（v1.1.0-rc.1など）は試しのリリースとして、caskを更新しないようにしました。

## winget：マニフェストを出して承認を待つ

wingetは、Microsoftのリポジトリ microsoft/winget-pkgs に、YAMLのマニフェスト（アプリの情報を書いたファイル）をプルリクエストで出して登録します。注意点は次のとおりです。

- InstallerType: nullsoft（Tauriの -setup.exe はNSISというインストーラー作成ツール製）
- Scope: user（既定で %LocalAppData% に入り、管理者権限を求めない）
- ProductCode：インストール済みのアプリを見つけるための値。NSISではレジストリの「アンインストール」の下のキーの名前になる

出す前に、Windows 11の実機で winget validate --manifest、winget settings --enable LocalManifestFiles、winget install / uninstall --manifest を試し、入る場所やレジストリのキー名を確かめています。

## 現場で見るところ

レビューでは「UpgradeBehaviorはuninstallPreviousにすべき」「ProductCodeは表示名に見える」と指摘されましたが、実機で確かめた結果を添えて今の値のままにしました。筆者は「実機で確かめていなかったら、指摘のとおりに直して、かえって動かなくしていたかもしれない」と書いています。

自動の検証は40分ほどで通ったものの、新しいパッケージはボランティアのモデレーターの承認待ちで、10月31日に出してから1カ月以上たっても承認されていません。筆者がGitHubの検索で数えたところ、開いている新規パッケージのプルリクエストは12月1日時点で5,481件あり、処理より増えるほうが速いため、承認までに数カ月かかる可能性もあるとしています。
