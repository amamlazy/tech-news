---
title: "「AWS AI Factories」で、ClaudeとOpenAIのモデルを自社のデータセンター内で利用可能に　データを外に出さずに最先端AI"
summary: "AWSは、顧客のデータセンターにAI用の基盤を持ち込んで運用まで行う「AWS AI Factories」で、AnthropicのClaudeとOpenAIのモデルを提供すると発表しました。データを社外に持ち出さずに最先端のAIを使いたい企業向けで、現在はプレビュー版です。"
points:
  - "AWS AI Factoriesは、AWSが顧客のデータセンターにサーバーやGPUなどを持ち込み、運用まで担うサービス"
  - "その上でAmazon Bedrockを通じ、OpenAIとAnthropicのモデルをAWSが運用込みで提供する"
  - "Claude公式アカウントは「プロンプトも出力も顧客のデータセンター内にとどまる」と投稿"
category: ai
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/aws_ai_factoriesclaudeopenai_chatgpt.html"
publishedAt: "2026-12-04T06:45:00+09:00"
---
AWS AI Factoriesは、AWSが顧客のデータセンターの中にAI専用の基盤を作り、運用まで引き受けるサービスです。今回、その上でAnthropicの「Claude」とOpenAIのモデルを使えるようになると発表されました。

## 何が発表されたか

Publickeyによると、AWSはAWS AI Factoriesの新しいサービスとして、OpenAIとAnthropicが提供するAIモデルへの対応を発表しました。

- AWS AI Factoriesで顧客のデータセンター内に作ったAI基盤の上で、Amazon Bedrock（AWSでさまざまなAIモデルを使えるサービス）を通じて、OpenAIとAnthropicのモデルを提供する
- AIモデルの運用も含めて、AWSがマネージドサービス（運用を任せられるサービス）として提供する
- 顧客は自社のデータセンター内にデータを置いたまま、ChatGPTやClaudeなどの強力なAIを使える
- 現在はプレビュー版

## AWS AI Factoriesとは

AWS AI Factoriesは約1年前に発表されたサービスです。AWSが独自のAI用チップ「Trainium」やNVIDIAのGPUを含むサーバー、ネットワーク、ストレージを顧客のデータセンターに持ち込み、高性能なAI基盤を作って運用します。顧客は、自社内で動くAWSのリージョン（拠点）として、Amazon EC2やAmazon Bedrock、Amazon SageMakerなどを使えます。

AWSには以前から、顧客のデータセンターにAWSの基盤を持ち込む「AWS Outposts」がありますが、AI Factoriesはそれとは別の、AIに特化した大規模なサービスという位置付けです。

## 各社の発信

Claudeの公式Xアカウントは「承認された地域で、AWS AI Factoriesを通じてClaudeがオンプレミス（自社設備）で使えるようになった。プロンプトと出力は顧客のデータセンター内にとどまり、AWSがインフラを構築・運用する」と投稿し、いいね7,800件を超えました。OpenAIについては、前日の記事で伝えたAWSとの「FDE」協業とあわせて発表されています。

## 現場で見るところ

金融や公共など、データを社外のクラウドに出しにくい業界にとって、最先端のモデルを自社設備で使える選択肢が増えます。「どの地域で使えるか」「料金はどうなるか」はまだ限られた情報しかないため、正式版の条件を待って検討するのがよさそうです。
