---
title: "2.6GBで動く小型AIモデル「Marlin-4B」が公開　手元のMacで毎秒約115トークンを生成"
summary: "Simeron Technologiesが、小型のAIモデル「Marlin-4B」をGitHubで公開しました。開発元の評価では、4GB以下のモデルの中で最も高い平均スコアを記録しており、Ollamaやllama.cppで手元のパソコンに導入できます。"
points:
  - "4ビットに圧縮したMarlin-4Bは2.6GBで、Apache-2.0ライセンス"
  - "Apple M4 Maxで毎秒114.9トークンを生成"
  - "評価は開発元によるもので、より大きなモデルが上回る試験もある"
category: ai
sourceName: "GitHub"
sourceUrl: "https://github.com/simeronAI/marlin"
publishedAt: "2026-12-30T07:10:06+09:00"
---

Marlinは、Simeron TechnologiesのKonstantinos Sarantinos氏とGregory Sarantinos氏が開発したオープンなAIモデル群です。学習済みのデータを公開するオープンウェイトのモデルで、自分のパソコン上で動かせます。

## 公開されたモデル

中心となるMarlin-4Bは、Alibabaの「Qwen3.5-4B」をもとに学習しています。データを4ビットに圧縮した版の容量は2.6GBで、最大256Kトークン（AIが文章を処理する単位）の文脈を扱えます。Marlinは、同じ計算を繰り返すタイプの言語モデルに、計算途中の情報を覚えておく専用の記憶領域を追加する仕組みです。

## 開発元が示した性能

数学、プログラミング、知識問題など6種類の試験の平均は66.0％でした。開発元によると、Apple M4 Maxで毎秒114.9トークンを生成し、Mistralの24Bモデル「Devstral Small 2 24B」（平均65.1％）などを上回りました。Bは10億を意味し、AI内部の調整値の数を表します。

一方、同じ表では「Gemma 4 12B」が平均78.0％、「Qwen3.5-9B」が68.8％と、容量の大きいモデルのほうが高得点でした。いずれも開発元自身による評価で、測定の元データはリポジトリに公開されています。9B版やNVIDIAのモデルをもとにした派生版もあります。

## 試し方

READMEでは、次のコマンドで試せると案内されています。

```sh
ollama run hf.co/SimeronAI/Marlin-4B --hidethinking
```

llama.cppで使う場合は、バージョン1.2.0以降が必要です。
