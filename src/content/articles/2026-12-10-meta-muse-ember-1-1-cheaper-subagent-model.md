---
title: "Meta、軽量AIモデル「Muse Ember 1.1」を公開　タスク単価は約半分、12月15日まで無料"
summary: "Metaは12月8日（米国時間）、コスト効率を重視したAIモデルの新版「Muse Ember 1.1」を公開しました。エージェントやコーディングなど全評価で前版を上回りつつ、タスクあたりのコストを約半分に抑え、API料金も30%下げています。"
points:
  - "API料金は100万トークンあたり入力0.07ドル・出力0.35ドルで、1.0より30%安い"
  - "「Agents' Last Exam」が61.6から66.4に向上するなど全評価で前版超え"
  - "大きなモデルが計画し、Emberが実作業を担う「サブエージェント」向けと位置づけ"
category: ai
sourceName: "Impress Watch"
sourceUrl: "https://www.watch.impress.co.jp/docs/news/2163418.html"
publishedAt: "2026-12-10T06:45:00+09:00"
---
「Muse Ember」は、Metaが11月に発表した、AIエージェントが日常的に何度も繰り返す処理（ツール呼び出し、コーディングの小作業、文書からの情報抽出など）向けの、安くて速いAIモデルです。その新版「Muse Ember 1.1」が12月8日（米国時間）に公開されたとImpress Watchが報じました。

## 何が変わったか

Muse Ember 1.1は、エージェント、コーディング、マルチモーダル（画像なども扱う）作業のすべてで性能を上げながら、タスクあたりのコストを約半分にしたとされます。

- API料金は100万トークンあたり入力0.07ドル、出力0.35ドルで、Muse Ember 1.0より30%安い
- 12月15日までは無料で利用できる
- Muse CodeとMeta Model APIで「muse-ember-1.1」として使えるほか、Google Cloud、Cloudflare、Oracle、OpenCode、OpenRouter、Vercel、Boxからも利用可能

## 性能

エフォートレベル（考える量の設定）をmaxにした場合、ベンチマーク「Agents' Last Exam」は66.4（1.0は61.6）、「Personal Superintelligence Index Best result」は50.6（同46.7）など、すべての評価で前版を上回りました。Claude Haiku 5.5（max）やGPT-6 Luna（max）と比べても、「FrontierCode 2.0.1-AA」でHaiku 5.5に及ばなかった以外はすべて上回ったとしています。

## どう使うモデルか

Metaは、Muse Emberが特に「サブエージェント」として力を発揮すると説明しています。Muse Wonderのような大きなモデルが計画を立て、Muse Emberが実際の処理を担う、という分担です。エージェントが1セッションで数百回送るようなコーディングの小作業や、長い文書の読み取り、画像の細部の抽出などに向いているといいます。エージェントの運用コストを下げたいチームにとって、「安いモデルに任せる部分」を見直すきっかけになりそうです。
