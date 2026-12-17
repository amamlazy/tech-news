---
title: "Mistral AI、NVIDIAと開発したオープンモデル「Mistral 5 Nano」「Mistral 5 Flash」をプレビュー公開"
summary: "仏Mistral AIが、NVIDIAと共同で開発したオープンウェイトのAIモデル「Mistral 5 Nano」と「Mistral 5 Flash」をプレビューとして公開しました。大きさのわりに高い性能をうたい、サイバー防御の用途にも力を入れています。"
points:
  - "Nanoは総950億パラメーター（1回に使うのは70億）、Flashは総4220億（同240億）"
  - "NanoはNVIDIA Hopper GPU 1枚で動かせるとしており、防御タスクで自分の28倍の大きさのモデルと並ぶ最高得点"
  - "重みはHugging Faceで公開。API料金はFlashが入力100万トークンあたり0.21ドル、Nanoが0.105ドル"
category: ai
sourceName: "Mistral AI"
sourceUrl: "https://mistral.ai/news/mistral-5/"
publishedAt: "2026-12-18T07:25:00+09:00"
---
Mistral AIは、フランスのAI企業で、モデルの中身（重み）を公開する「オープンウェイト」のAIモデルを多く出していることで知られます。今回発表した「Mistral 5 Nano」と「Mistral 5 Flash」は、NVIDIAと共同で開発した新しいオープンモデルで、愛称は「NemoChonks」です。

## 2つのモデルの特徴

Mistralによると、Nanoは総パラメーター数（AIの知識を表す数値の数）が950億で、処理のたびに実際に使われるのは70億です。平均的な最先端モデルの約10分の1の大きさで最先端級の賢さを実現し、NVIDIA Hopper GPU 1枚で動かせるとしています。

Flashは総4220億パラメーター（実際に使うのは240億）で、DeepSeek、GLM、Qwenの最新モデルに匹敵する性能を、かなり小さいサイズで実現したとしています。複数の評価をまとめた「AA Intelligence Index」では40.4点を記録し、米国製のオープンウェイトモデルをすべて上回ったとしています。どちらもプレビュー版で、今後も改善が続くとしています。

## 得意分野

- **知識労働**：Flashは非公開の評価「AA-Briefcase」でGemini 4 Neonに匹敵するとしています
- **物理**：研究レベルの物理の問題を扱うベンチマーク「CritPt」で、Flashはオープンモデルの中で最高だったとしています
- **半導体設計**：NVIDIAのベンチマーク「CVDP」で、FlashはDeepSeek V4.1を上回り、はるかに大きいKimi K3.1との差は2ポイント以内だったとしています
- **3DやCAD**：機械設計の図面を読み解く社内評価で、FlashとNanoはDeepSeek V4.1やKimi K3.1、Opus 5.5を上回ったとしています

## サイバー防御と安全性

Mistralは、サイバー防御向けの高性能なモデルは米国企業のホスト型APIでしか使えないことが多いと指摘し、自社の環境で動かせる防御用モデルの必要性を訴えています。防御タスクを測る「Artificial Analysis Cyber Index」では、Nanoが自分の28倍の大きさのモデルと並んで、オープンモデルの最高得点になったとしています。

また、悪意のあるサイバー関連の依頼を断る割合は、最先端のオープンウェイトモデルの中で最も高いとしています。一方で、レッドチーム演習（攻撃者の立場で安全性を確かめる訓練）などの正当な攻撃側の検証には、本人確認（KYC）を求める「Cyber Program」を通じて、審査を通ったパートナーに利用を認めるとしています。

## 入手方法と料金

重みはHugging Faceから入手でき、OpenRouterやMistralのプラットフォームでも使えます。プレビュー期間のAPI料金は、Flashが入力100万トークンあたり0.21ドル（キャッシュ済みの入力は0.025ドル）、出力0.60ドル、Nanoが入力0.105ドル（同0.0125ドル）、出力0.30ドルです。ライセンスは「Mistral Ecosystem Open-Weight」とされています。
