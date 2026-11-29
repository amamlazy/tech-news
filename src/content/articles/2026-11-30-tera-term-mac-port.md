---
title: "Windows定番のターミナル「Tera Term」にMac版　原作者公認、.ttlマクロや設定ファイルもそのまま使える"
summary: "Windowsで長く使われてきたターミナルソフト「Tera Term」を、macOSに移植した「Tera Term Mac」が公開されました。原作者の許可を得たオープンソースの独立プロジェクトで、Windows版のTTLマクロや設定ファイルをそのまま扱えるのが特徴だと窓の杜が紹介しています。"
points:
  - "SSH、Telnet、シリアルポート、ローカルシェルに接続でき、Shift_JISやEUC-JP、日本語入力にも対応"
  - "TTLマクロは全命令を実装したとされ、Windows版の「.ttl」や「TERATERM.INI」を読み込める"
  - "macOS 11以降、Apple SiliconとIntelの両方に対応。ライセンスはMIT（本家由来部分はBSD）"
category: backend
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/serial/yajiuma/2159779.html"
publishedAt: "2026-11-30T06:30:00+09:00"
---
Tera Term（テラターム）は、寺西高氏が1994年に公開したWindows用のターミナルソフトです。サーバーにSSHでログインしたり、ネットワーク機器にシリアルケーブルでつないだりするときの定番ツールで、現在はTeraTerm Projectがオープンソースとして保守しています。

## 何が公開されたか

窓の杜によると、satoru.net（@satorunet）氏が11月20日、「Tera Term」のmacOS移植版「Tera Term Mac」を公開したとXに投稿しました。原作者の許可も得ているとのことです。

かつて寺西氏が作っていたMacintosh版も同じ「Tera Term Mac」という名前でしたが、今回のものは本家Windows版とは独立した新しい移植プロジェクトです。不具合の報告などは送り先を間違えないよう注意が必要です。

## 主な機能

- シリアルポート、SSH、Telnet、生のTCP、ローカルシェルへの接続
- VT100/xterm互換の端末。256色・TrueColor、UTF-8/Shift_JIS/EUC-JP、日本語入力に対応
- Tera Termの自動操作スクリプト「TTLマクロ」に対応。開発元は全命令を実装したとしており、Windows版の「.ttl」ファイルも実行できる
- メニューバーに常駐する接続先ランチャー「TeraTerm Menu」。パスワードはmacOSのキーチェーンに保存
- Windows版の設定ファイル「TERATERM.INI」を読み込める
- ログの記録、XMODEM/YMODEM/ZMODEM/Kermitによるファイル転送
- タブと、1つのウィンドウに画面を並べる「窓割り」

対応OSはmacOS 11（Big Sur）以降で、Apple SiliconとIntelの両方で動きます。配布アプリは署名・公証済みで、DMGファイルからアプリを「アプリケーション」フォルダーへドラッグすればインストールできます。リポジトリ作成から1週間足らずでv0.6.1まで進んでおり、開発は活発なようです。

## 現場で見るところ

ネットワーク機器の設定や検証の手順を、TTLマクロで自動化している職場は少なくありません。これまで「マクロがあるのでWindowsから離れられない」という人にとって、Macでも同じマクロや設定を使える選択肢ができたのは大きな意味があります。業務で使う前に、手持ちのマクロが期待どおり動くか、検証用の環境で一度確かめておくのがおすすめです。
