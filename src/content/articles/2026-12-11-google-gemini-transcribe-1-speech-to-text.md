---
title: "Google、文字起こしAI「Gemini Transcribe 1」と「Transcribe Live 1」を公開　最大8時間の音声、専門用語1,000語を登録可能"
summary: "Googleが、音声を文字にする新しいAIモデル「Gemini Transcribe Live 1」と「Gemini Transcribe 1」を公開しました。電話の雑音に強いリアルタイム版と、最大8時間の録音を処理できる版で、専門用語を最大1,000語まで登録して正しく書き取らせられます。"
points:
  - "Live 1はリアルタイム向けで88言語、Transcribe 1は録音向けで93言語に対応"
  - "最大8時間の録音を単語ごとの時刻付きで処理し、15分未満なら最大8人の話者を分けられる"
  - "Gemini APIとGoogle AI Studioで提供開始。GeminiアプリやYouTubeの自動字幕にも順次"
category: ai
sourceName: "Google"
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
publishedAt: "2026-12-11T08:15:00+09:00"
---
Googleは、話し言葉を文字に起こす「音声認識（スピーチ・トゥ・テキスト）」のAIモデルを2つ公開しました。名前の付け方を新しくした最初のGemini音声モデルで、従来の「Gemini 3.5 Transcribe」系の後継にあたります。

## 2つのモデルの違い

- **Gemini Transcribe Live 1**：リアルタイム（ストリーミング）向け。音声で応答するAIエージェント（ボイスエージェント）や、電話の音声（8kHzの圧縮された音）を想定。短い返事や、口で読み上げた英数字の口座番号なども聞き取りやすくした。88言語に対応
- **Gemini Transcribe 1**：録音済みの音声をまとめて処理する「バッチ」向け。最大8時間の音声を扱え、単語ごとのタイムスタンプ（時刻情報）が付く。15分未満の録音なら最大8人の話者を区別できる。93言語に対応し、前のモデルより約30%速い

どちらも、業界用語や薬の名前などの「カスタム語彙」を1リクエストで最大1,000語渡せます。話された言語を自動で判別して言語タグを返すので、アプリ側で言語を選ばせる手間も省けます。

## 精度の数字

Googleによると、音声認識の比較サイト「Voice Arena」で、Live 1はストリーミングの単語誤り率（WER：書き取りを間違えた単語の割合）と固有名詞の正確さで1位、録音音声では3位でした。Artificial Analysisの評価では、Live 1がストリーミングWER 2.6%（全体3位）、Transcribe 1が非ストリーミングで2.2%（前モデルの2.6%から改善）としています。25の主要言語のうち19言語で誤り率5%未満だったそうです。

## どこで使えるか

- 開発者：Gemini APIとGoogle AI Studioで本日から
- 企業：Gemini for businessのAPIとコンソールで一般提供
- 一般利用者：GeminiアプリとYouTubeの自動字幕（ショート動画を含む）で提供開始。ChromeとGoogle Antigravityにも順次

音声エージェント向けの基盤であるPipecat、Agora、LiveKit、StreamはすでにLive 1の組み込みを進めているとのことです。会議の議事録や動画字幕を自分で作っている人にとっては、専門用語の登録と話者分けが実用面のポイントになりそうです。
