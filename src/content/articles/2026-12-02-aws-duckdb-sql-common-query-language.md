---
title: "AWS、「DuckDB SQL」を共通のデータ分析言語に　Athena、EMR、Redshiftが同じクエリで動く方向へ"
summary: "AWSはre:Invent 2026のCEOキーノートで、データ分析用データベース「DuckDB」を次世代のデータ分析基盤と位置づけ、Amazon AthenaにDuckDBを採用したと発表しました。今後はEMRやRedshiftにも広げ、どのサービスでも同じDuckDB SQLで分析できるようにするとPublickeyが伝えています。"
points:
  - "DuckDB版のAthenaは従来比で最大2倍速く、100GB以上の処理では最大50%のコスト削減"
  - "AWSは開発元のDuckLabsを2026年8月に買収済み。EMRとRedshiftにも採用予定"
  - "DuckDBはオープンソースのまま、アムステルダムのDuckLabsチームが開発を主導すると表明"
category: backend
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/awsduckdb_sqlawsamazon_athenaamazon_emramazon_redshift.html"
publishedAt: "2026-12-02T07:15:00+09:00"
---
DuckDB（ダックディービー）は、1台のパソコンやサーバーの上で、表形式のデータを高速に集計・分析できるオープンソースのデータベースです。SQLite のようにインストールが簡単で、データ分析の分野で人気が急に高まっていました。

## 何が発表されたか

Publickeyによると、AWSのマット・ガーマンCEOはre:Invent 2026のキーノートで「DuckDBは欠かせない存在だ。AWSにおける次世代のデータ分析基盤にしようと考えている」と述べ、DuckDB SQLをAIエージェント時代に向けたAWS共通のクエリ言語（データを問い合わせる言葉）にしていく考えを示しました。

AWSは今年8月に、DuckDBの開発元であるDuckLabsを買収しています。

## Athenaから順に採用

まず、Amazon S3に置いたデータにそのままSQLで問い合わせできるサービス「Amazon Athena」にDuckDBを採用しました。

- 従来のAthenaより最大2倍の速さでクエリを実行
- 100GB以上のデータ処理では最大50%のコスト削減

今後は、SparkやTrinoなどで大量のデータを分散処理するマネージドサービス「Amazon EMR」と、データウェアハウス（分析用の大規模データベース）「Amazon Redshift」にもDuckDBを採用する予定です。実現すれば、AWSのどの分析サービスでもDuckDB SQLが共通の言語として使えるようになります。

## オープンソースは維持

DuckLabs共同創業者のハンネス・ミューライゼン氏は、DuckDBは今後もオープンソースとして維持し、オランダ・アムステルダムのDuckLabsチームが引き続き開発を主導するとキーノートで明らかにしました。同時に発表された分散処理版「DuckDB Scales」は別記事で紹介しています。
