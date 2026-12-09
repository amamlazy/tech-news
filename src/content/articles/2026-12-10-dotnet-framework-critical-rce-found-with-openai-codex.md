---
title: "「.NET Framework」に“緊急”の脆弱性、OpenAIのAIを使って発見　Windowsの更新を"
summary: "Microsoftは12月8日（米国時間）、ASP.NETの実行時コンパイル処理にある深刻な脆弱性（CVE-2026-142748）を修正する更新を公開しました。研究者がOpenAIのCodexなどを使って発見したもので、認証なしで任意のコードを実行される恐れがあります。"
points:
  - "CVSS 9.8の「緊急」で、細工したリクエストだけで任意のコード実行の恐れ"
  - "Searchlight Cyberの研究者がOpenAIのCodexと「Daybreak」のモデルで発見"
  - ".NET 5以降と.NET Coreは影響なし。Windowsの更新と再起動を"
category: backend
sourceName: "ITmedia NEWS"
sourceUrl: "https://www.itmedia.co.jp/news/article/2612/09/2000003868/"
publishedAt: "2026-12-10T07:40:00+09:00"
---
「.NET Framework」は、Windowsで動く業務アプリやWebアプリの土台としてMicrosoftが長年提供してきた開発・実行基盤です。12月の月例更新で、この中のWebアプリ基盤「ASP.NET」に深刻な脆弱性が見つかり、修正が配布されたとITmedia NEWSが報じました。

## 何が問題か

脆弱性（CVE-2026-142748）は、ASP.NETの「実行時コンパイル」（アクセスされたときにページのコードをその場でコンパイルする仕組み）に存在します。攻撃者は認証なしで細工したリクエストを送るだけで、影響を受けるWebアプリの権限で任意のコードを実行できる可能性があり、ユーザーの操作も必要ありません。深刻度は4段階で最も高い「緊急」、CVSS基本スコアは9.8です。公開時点で悪用は確認されていませんが、今後悪用される可能性は高いとされています。

影響は「Exchange Server」や「SharePoint Server」にとどまらず、ASP.NETの実行時コンパイルを使うサードパーティー製アプリにも及ぶ可能性があります。「.NET 5」以降と「.NET Core」は影響を受けません。

## AIで見つかった脆弱性

OpenAIの公式ブログによると、発見したのは英Searchlight Cyberの研究者アダム・キューズ氏で、OpenAIのコーディングエージェント「Codex」と、サイバーセキュリティ向けの取り組み「Daybreak」で提供されるAIモデルを活用しました。この脆弱性は「NemesIIS」と呼ばれています。OpenAIと研究チームは影響範囲を調べてMicrosoftと米CISAに情報を渡し、修正を待つ間にもCodexで暫定的な防御策の開発と検証を進めたといいます。

OpenAIは、AIの能力向上で古いソフトウェアからも未知の脆弱性が見つかるペースが上がる一方、攻撃側も同じAIを使えるため、防御側に残された時間は短くなると指摘しています。

## 現場ですること

Microsoftは、影響を受けるすべてのWindowsとWindows Serverに速やかに更新を当て、再起動するよう呼び掛けています。古い.NET Frameworkのアプリを社内で動かしているサーバーは、適用状況をまず確認しておきたいところです。
