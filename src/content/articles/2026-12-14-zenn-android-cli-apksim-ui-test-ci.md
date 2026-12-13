---
title: "【実践】Android CLIの隠し機能「apksim」でエミュレーターなしにUIテスト　CIの準備〜実行が約4分15秒から約15秒に　Zenn"
summary: "AndroidエンジニアのsyarihuさんがZennで、GoogleのAndroid CLIに隠れている実験機能「apksim」を試した実践レポートを公開しました。エミュレーターを起動せずにアプリを直接動かせ、GitHub Actionsでは同じUIテストの準備から終了までが約4分15秒から約15秒に縮んだといいます。"
points:
  - "ANDROID_CLI_APKSIM=1を付けて使う。起動は約1.6秒、メモリは約0.5GB"
  - "adbdモードでは本物のadbから端末に見え、AGP 9.5.3ならconnectedAndroidTestがそのまま通る"
  - "他アプリへのIntentやシステムUIは無く、タイムゾーンはUTC固定などの制限あり"
category: frontend
sourceName: "Zenn（syarihu）"
sourceUrl: "https://zenn.dev/syarihu/articles/bbfb782fef0ebc"
publishedAt: "2026-12-14T07:00:00+09:00"
---
この記事は、AndroidエンジニアのsyarihuさんがZennに書いた実践レポートの紹介です。apksimは、Googleのコマンドラインツール「Android CLI」（`android`コマンド）に含まれる、まだ公式には案内されていない実験的な機能です。エミュレーター（パソコン上でAndroid端末をまるごと再現するソフト）も仮想マシンも使わず、1つのアプリ（APK）をMacやLinuxの上で直接、1つのウィンドウで動かします。

## apksimの中身

筆者がXで見かけた投稿によると、Mac向けに作ったAndroidの実行環境（ART）の上でAndroid 17のフレームワークを動かし、システムのサービスはアプリのプロセス内の偽物に置き換えています。初回実行時に277.5MBのパックがダウンロードされ、中身はAOSPのandroid-17.0.0_r1（API 37）から作られたものでした。試したのはAndroid CLI 1.1.17205650です。リリースノートにもドキュメントにも記載がなく、仕様が変わる可能性があると筆者は注意しています。

## 手順1：アプリを動かす

環境変数を付けてAPKのパスを渡すだけで起動します。

```bash
ANDROID_CLI_APKSIM=1 android apksim -- app/build/outputs/apk/debug/app-debug.apk
```

`--headless`（ウィンドウを出さない）、`--timeout`、`--fresh`（データを消して起動）、`--profile`（phone、tablet、foldableなど）といったオプションがあります。終了コードで結果が分かり、0は正常終了、1はクラッシュ、3はANR（応答なし）、124はタイムアウトです。筆者の時刻表アプリ（Compose、Hilt、SQLiteなど）では、初回起動の流れや画面遷移、日本語表示まで問題なく動きました。

## 手順2：CIで起動確認

`--headless --timeout 30`で起動し、終了コードが124（時間内に落ちなかった）なら合格、というスモークテストをGitHub Actionsで組みました。ubuntu-latestとmacos-latestの両方で、KVM（Linuxの仮想化機能）の有効化もシステムイメージのダウンロードもなしに成功しています。LinuxではGPUが無いため自動でソフトウェア描画に切り替わりました。

## 手順3：UIテストを回す

`adbd`モードで起動すると、本物の`adb`から「emulator-5554」という端末として見えます。

```bash
ANDROID_CLI_APKSIM=1 android apksim -- adbd --instance ui-test --headless &
ANDROID_SERIAL=emulator-5554 ./gradlew connectedDebugAndroidTest
```

Android Gradle Plugin（AGP）9.5.3では、EspressoとCompose UIのテスト5件がそのまま通り、6秒で終わりました。一方、AGP 8系（8.6.0、8.13.2）では、テスト基盤が各コマンドの末尾に文字列を付け足す仕組みのため、1回に1コマンドしか受け付けないapksimのadbdに断られて動きませんでした。筆者は代わりに、`am instrument`を直接呼んで結果をJUnit XMLに変換するGradleタスクを自作しています。

## エミュレーターとの比較

ubuntu-latestでテストの準備から終了までを比べると、apksimが約15秒、エミュレーター（API 37）は約4分15秒でした。一番の差は端末の起動で、エミュレーターのブートが92秒かかるのに対し、apksimのadbdは1秒です。エミュレーターはディスクの空きが足りず、最初は起動すらしなかったといいます（apksimのパックはキャッシュから復元した条件です）。

## 注意点と使い分け

- 動くアプリは1つだけ。カメラやファイル選択など他のアプリを呼ぶIntentは落ちる。Espresso-Intentsで相手をスタブ（代役）にすればテストは通る
- ホーム画面、通知、ウィジェットなどのシステムUIは無い
- タイムゾーンがUTCに固定され、変える方法が見つからない
- 大画面で向きの指定を無視するAndroid 16以降の挙動は再現されない

筆者は、端末らしさが必要なテストに`@RequiresEmulator`のような目印を付け、PRごとの大半のテストはapksimで、目印付きだけをエミュレーターで回す分け方を提案しています。
