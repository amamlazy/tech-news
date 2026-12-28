---
title: "【Xで話題】swyx氏、Hacker Newsは10年間ほぼ変わらない1台のサーバー構成で1日7000万アクセスをさばいていると紹介"
summary: "AIエンジニア向けメディアLatent Spaceのswyx氏が、技術系ニュースサイト「Hacker News」は1台のサーバーで動く構成が過去10年間まったく変わっておらず、人とAIエージェントからの1日7000万アクセスを処理しているとXに投稿しました。"
points:
  - "swyx氏は、Hacker Newsの1台構成は過去10年間まったく変わっていないと投稿"
  - "人とエージェントから1日7000万の訪問を処理しているという"
  - "CPUはIntel Xeon E5-2637 v4、OSはFreeBSDで、データ用SSDとログ用ハードディスクをそれぞれミラー構成にしている"
  - "投稿はいいね273件、リポスト11件（取得時点）"
category: x-trend
sourceName: "X"
sourceUrl: "https://x.com/swyx/status/2137315027711643712"
publishedAt: "2026-12-29T08:16:00+09:00"
---

「Hacker News」は、Y Combinatorが運営する、技術やスタートアップの話題を扱うニュースサイトです。「ミラー構成」とは、同じデータを2台のディスクに同時に書き込み、片方が壊れてもデータを守る仕組みです。swyx氏（@swyx）は、AIエンジニア向けの情報発信で知られる人物です。

## 投稿の内容

swyx氏は12月28日午前7時29分ごろ（日本時間）、次のように投稿しました。

「HN's single box architecture is completely unchanged in the last 10 years, now handling 70M visits/day from humans and agents.」

訳すと、「Hacker Newsの1台のサーバーによる構成は、過去10年間まったく変わっておらず、今では人とエージェントからの1日7000万アクセスを処理している」という意味です。

投稿では構成も紹介されており、CPUは「Intel Xeon E5-2637 v4 @ 3.50GHz」、OSはFreeBSD、CPUは2基で各4コア、1コアあたり2スレッドとされています。データ用にはミラー構成のSSD、ログ用にはミラー構成の磁気ディスク（UFS）を使っているといいます。

## 反応

この投稿は、取得時点でいいね273件、リポスト11件、返信228件、表示約2万9000回となっています。
