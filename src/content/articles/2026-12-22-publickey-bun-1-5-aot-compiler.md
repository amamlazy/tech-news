---
title: "Bun 1.5、JavaScript/TypeScriptをマシンコードに変換するAOTコンパイラを搭載　起動は最大4.7倍速く　Publickey"
summary: "Anthropicが開発するJavaScript/TypeScriptの実行環境「Bun」の最新版「Bun 1.5」が、プログラムをあらかじめマシンコードに変換しておくAOTコンパイラを搭載しました。起動時の準備が要らなくなり、起動が最大4.7倍速くなったと説明されています。"
points:
  - "「bun compile」コマンドで、npmパッケージを含むアプリのコードをマシンコードに変換できる"
  - "Claude Codeを事前にコンパイルしたところ、メモリとCPUの使用量が40％減ったという"
  - "Vitest用のテストファイルの実行、アイドル時のサーバーCPU使用の71〜91％削減、圧縮処理の高速化なども追加"
category: backend
sourceName: "Publickey"
sourceUrl: "https://www.publickey1.jp/blog/26/bun_15javascripttypescriptaot.html"
publishedAt: "2026-12-22T07:06:00+09:00"
---
「Bun」は、JavaScriptやTypeScriptのプログラムを動かすための実行環境（ランタイム）で、Anthropicが開発しています。「マシンコード」とは、コンピューターのCPUが直接実行できる命令のことです。

## 何が追加されたか

Publickeyによると、Bunは最新版の「Bun 1.5」で、JavaScript/TypeScriptをマシンコードに変換する「AOTコンパイラ」を新機能として搭載しました。AOT（Ahead-Of-Time）は「事前」という意味で、プログラムを実行する前にあらかじめマシンコードへ変換しておく方式です。一方、実行しながら変換する方式はJIT（Just-In-Time）と呼ばれます。

新しく加わった「bun compile」コマンドを使うと、npmパッケージを含むアプリケーションのコードをマシンコードに変換でき、高速かつ省メモリで実行できるようになります。このAOTコンパイラは、すでに本番環境で使える品質に達していると説明されています。

## 速さと省資源の効果

AOTコンパイラで作ったプログラムは、起動時の準備（ウォームアップ）が要らないため、BunのJITコンパイルを使う場合より起動が最大4.7倍速くなるといいます。さらに、AnthropicのコーディングAI「Claude Code」を事前にコンパイルしたところ、メモリとCPUの使用量を40％削減できたと説明されています。

## そのほかの新機能

Bun 1.5ではほかに、Vitest用に書かれたテストファイルを実行できるようになったこと、アイドル時（何もしていない待ち状態）のサーバーのCPU使用を71〜91％削減したこと、gzipの圧縮処理が5倍、Brotliの圧縮処理が30倍速くなったことなどが挙げられています。あわせて、ESLint互換の高速なチェックツール「bun lint」や、TypeScript 7.1を対象にした「bun check」も紹介されています。
