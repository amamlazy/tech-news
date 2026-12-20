---
title: "Google、PCでAIを動かす「LiteRT」に新しい処理方式を追加　Gemma 4がNVIDIA GPUで最大1.6倍速く、NPUで省電力に"
summary: "Googleが、端末の中でAIを動かすためのソフト「LiteRT」に、半導体メーカーと共同開発した3つの処理方式を追加しました。オープンモデル「Gemma 4」を、NVIDIAのGPUでは最大1.6倍速く、AppleやIntelのNPU（AI処理専用の部品）では少ない電力で動かせるとしています。"
points:
  - "NVIDIA RTX GPU向けは「llama.cpp」より入力処理が1.6倍、出力生成が1.4倍速い"
  - "Apple Neural Engineでは文書要約が1.5倍速く、消費電力量は約13分の1"
  - "どの環境向けも「LiteRT」の共通の仕組みから選べ、環境ごとにコードを書き換えなくてよい"
category: ai
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/news/2166280.html"
publishedAt: "2026-12-21T07:08:00+09:00"
---
「LiteRT」は、Googleが提供する、パソコンやスマホなど手元の端末でAIモデルを動かすためのソフト（推論ランタイム）です。

## 追加された3つの処理方式

窓の杜によると、Googleは12月17日（現地時間）、LiteRTに新しい「バックエンド」（実際の計算を受け持つ部分）を追加したと発表しました。これまでもCPU向けの「XNNPACK」やGPU向けの「ML Drift」でGemma 4を動かせましたが、今回、半導体メーカーと共同で開発した3つが加わりました。

- **NVIDIA TensorRT RTX**（Windows／LinuxのNVIDIA RTX GPU向け）：「GeForce RTX 5080」で「Gemma 4 26B-A4B」を動かした場合、「llama.cpp」より入力の処理が1.6倍、出力の生成が1.4倍速い。最初の読み込み時に、モデルをそのGPUに合わせて自動で変換して保存するため、手作業での変換や専用のCUDAコードは要らない
- **Apple Core AI**（Apple Neural Engine向け）：M4 Pro搭載のMacBook Proで「Gemma 4 E2B」による文書要約をした場合、LiteRT標準のGPU処理より1.5倍速く、消費電力量は約13分の1
- **OpenVINO**（Intel Core Ultra シリーズ3のNPU向け）：「Core Ultra 9 386H」で「Gemma 4 12B」を動かした場合、LiteRTの内蔵GPU利用時より出力生成が約1.3倍速く、1トークンあたりの消費電力量はおよそ半分

## 手元で動かす利点

端末のGPUやNPUで大規模言語モデル（LLM）を動かせば、AIアプリをオフラインで使え、応答の遅れも減らせます。クラウドの利用料を気にせずに済むことや、機密データを端末の外に出さなくてよいことも利点です。Apple Neural EngineやIntel NPUでは省電力を重視しており、GPUを画面表示やビデオ通話のために空けておけるとしています。

NVIDIA GPU向けは「Antigravity SDK」で選べる方式として、Apple向けは実験的な会議アシスタントアプリ「Foresight」で、Intel向けはオフラインの音声入力アプリ「Eloquent」で試せます。
