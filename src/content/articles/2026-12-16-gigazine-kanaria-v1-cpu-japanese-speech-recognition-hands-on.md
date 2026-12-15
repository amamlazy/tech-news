---
title: "【試してみた】CPUだけで日本語を文字起こしできる「Kanaria v1.0」　ノートPCでリアルタイム変換を確認"
summary: "東大発ベンチャーParakeetが公開した軽量な日本語音声認識モデル「Kanaria v1.0」を、GIGAZINEがノートPCのCPUだけで動かしてみたレポートです。音声AI実行ツール「speech.cpp」を使うと数コマンドで試せ、話してから数秒遅れで、ほぼ発話通りに文字になったといいます。"
points:
  - "約2億6200万パラメーターの小型モデルで、話し言葉の書き起こしに強く、CER 6.14%とされる"
  - "Windowsではインストール用コマンド1行の後、speech serve --open --device cpu で起動"
  - "Apache License 2.0のオープンウェイトで、Hugging Faceで公開されている"
category: ai
sourceName: "GIGAZINE"
sourceUrl: "https://gigazine.net/news/20261215-parakeet-kanaria-asr-transcribe/"
publishedAt: "2026-12-16T07:32:00+09:00"
---
この記事は、GIGAZINEが文字起こしAI「Kanaria v1.0」を実際に動かしてみたハンズオンレポートの紹介です。Kanariaは、東京大学発のベンチャー企業Parakeetが公開した日本語の音声認識モデルで、高性能なGPU（画像処理用の半導体）がなくてもCPUだけで動くのが特徴です。

## Kanaria v1.0とは

GIGAZINEによると、Kanaria v1.0は約2億6200万パラメーター（AIの規模を表す数）の軽量なモデルです。Parakeetの発表では、話し言葉の書き起こしに強く、日本語音声認識のベンチマーク「asr-ja-bench」の5データセットでCER（文字の誤り率）6.14%を記録したとしています。比較対象の「Haas-ja-v1.0」も上回ったそうです。

Parakeet製の文字起こしアプリ「Parapper」や、ブラウザで動くデモアプリでも使えます。モデルはオープンウェイト（中身が公開されたモデル）としてHugging Faceで公開されており、ライセンスはApache License 2.0です。

## 試した手順

GIGAZINEは、Kanaria v1.0にすでに対応していた音声AI実行ツール「speech.cpp」で、リアルタイム文字起こしを試しています。

1. WindowsのPowerShellで次のコマンドを実行してインストール
   `irm https://raw.githubusercontent.com/nyosegawa/speech.cpp/main/install.ps1 | iex`
2. インストール済みなら`speech update`で最新版に更新
3. CPUでの性能を見るため、`speech serve --open --device cpu`で起動
4. 画面の「Live」を開き、文字起こしモデルに「kanaria-v1.0」、発話区間の検出に「silero-vad」を選んで「Start」

## 結果

マイクに向かって話すと、話したタイミングから数秒遅れで、ノートPCのCPUだけで文字起こしができたといいます。精度も高く、「バージョン1.0」が「バージョン十」と認識された以外は発話通りにテキスト化されました。

## 押さえておきたい点

- クラウドのGPUに頼らず、手元のPCのCPUだけで処理できた
- 高価なGPUがない普通のノートPCでも実用的な速さで動いた
- 「1.0」のような数字の読み方は誤って認識された例があった

会議メモや取材の書き起こしを手元のPCで済ませたい人にとって、試す価値のある選択肢と言えそうです。
