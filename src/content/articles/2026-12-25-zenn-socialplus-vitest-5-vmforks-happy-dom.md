---
title: "【やってみた】Vitest 5でpoolを「vmForks」にし、happy-domへ替えたら、フロントエンドのテストが約120秒から約3分の1に　Social PLUSの実践記事"
summary: "Social PLUSのたくびーさんが、Vitestを使ったフロントエンドのテストを速くした手順をZennで紹介しています。バージョンを5に上げただけではほとんど変わらず、poolをvmForksにし、テスト環境をhappy-domにしたことで、約120秒かかっていたテストが約70％短くなりました。"
points:
  - "Vitest 4から5へ上げただけでは、約120秒が119秒になっただけだった"
  - "poolをvmForksにすると約61秒、vmThreadsでは約52秒まで短縮"
  - "さらにenvironmentをhappy-domにすると約33秒になり、全体で約70％減"
  - "mswが使う機能が足りずにエラーが出たため、setupFilesで不足分を補った"
category: frontend
sourceName: "Zenn"
sourceUrl: "https://zenn.dev/socialplus/articles/a06277d632f76d"
publishedAt: "2026-12-25T07:48:00+09:00"
---

Vitestは、JavaScriptやTypeScriptのプログラムが正しく動くかを確かめる「テスト」を実行するためのツールです。この記事は、Social PLUSのたくびーさんによる、テストの実行時間を縮めた実践（やってみた）記事です。

## きっかけ

たくびーさんは、Vitest公式ブログで新しいバージョンのリリース記事を見つけ、「Performance Improvements」という見出しに期待して、中身をよく見ずにアップデートしたそうです。しかし、上げただけでは大きな変化がなく、がっかりしたといいます。

よく読むと、そこには設定ごとにどれくらい速くなったかの比較表があり、vmThreadsやvmForksの高速化が重点的に書かれていました。ところが自分たちのリポジトリではpool（テストをどの方式で並列実行するかの設定）を指定していなかったため、ここを変えれば速くなるのではと考えて試しています。

## 改善前の状態

改善前は、Vitest 4で、poolは既定の「forks」でした。100ファイル超、約450ケースのテストに、ローカル（ワーカー4つ）で約120秒かかっていたといいます。CI（変更のたびに自動でテストする仕組み）ではさらに時間がかかっていました。

## バージョンアップだけでは変わらず

まずVitestを4から5に上げましたが、120秒が119秒になっただけでした。

## poolを変更

次にpoolを変更したところ、「WritableStream is not defined」というエラーが出ました。調べると、APIの応答を模擬するライブラリ「msw」が使うWritableStreamが、その環境には存在しないことが原因でした。setupFiles（テスト開始前に読み込むファイル）で、Node.jsの `node:stream/web` からReadableStream、TransformStream、WritableStreamを読み込み、足りないものだけを補うようにして解決しています。

結果は、vmForksで平均61秒（48％減）、vmThreadsで平均52秒（55％減）でした。たくびーさんは、Vitestが遅くて困っている人はすぐこの設定を試してほしいと書いています。

## テスト環境をhappy-domへ

さらに、jsdom（ブラウザの画面を模したテスト環境）より速いとされるhappy-domに置き換えました。ここでも「BroadcastChannel is not defined」というエラーが出ましたが、これもmswが使う機能で、setupFilesで補って解決しています。うれしい誤算として、jsdomのときに足したコードは不要になったそうです。

happy-domにした結果は平均33秒で、pool変更後からさらに約36％短くなりました。取り組む前と比べると、約70％の削減です。

## isolate: falseも試したが採用せず

テストの高速化でよく挙げられる「isolate: false」（テストごとの隔離をやめる設定）も試しています。全体で約30秒と最速でしたが、失敗するテストが多く、直すにはテストやコード自体の修正が必要でした。速さに対して修正量が見合わないと判断し、採用していません。また、isolate: falseはvmThreadsやvmForksと一緒には使えないそうです。
