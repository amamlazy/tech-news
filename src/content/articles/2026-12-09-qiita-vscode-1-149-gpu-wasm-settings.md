---
title: "【やってみた】VS Code 1.149の「速くなる」2つの実験設定を有効化　GPU描画とWebAssembly版ハイライトの手順と注意点"
summary: "VS Code 1.149で入った、エディタを軽くする2つの実験的な設定を、Qiitaの筆者が自分の環境で有効にし、公式の測定結果と合わせてまとめたハンズオン記事です。設定方法、効いているかの確かめ方、日本語の表示ずれなど既知の問題まで整理しています。"
points:
  - "editor.textMateWebAssemblyで色付けが多くの言語で2〜3倍速く。反映にはReload Windowが必要"
  - "editor.experimentalGpuAccelerationは重い画面のスクロールでCPU時間を最大57%削減"
  - "GPU描画の日本語混在行のずれはInsidersで修正済み、Stable 1.149.0には未反映"
category: frontend
sourceName: "Qiita"
sourceUrl: "https://qiita.com/shahin0809/items/e55faa315d644e9f0491"
publishedAt: "2026-12-09T05:00:00+09:00"
---
この記事は、Qiitaに投稿されたロホマン シャヒン氏（Microsoft Student Ambassadors）によるハンズオン記事の紹介です。VS Code（Visual Studio Code）はMicrosoftが開発する無料のコードエディタで、12月2日に公開されたバージョン1.149に、エディタ自体を速くする実験的（Experimental）な設定が2つ追加されました。

## 2つの設定は速くする場所が違う

| 設定 | 中身 | 効く場面 | 反映 |
| --- | --- | --- | --- |
| editor.textMateWebAssembly | 色付け（シンタックスハイライト）をRust製のWebAssembly版にする | 大きいファイルで全体に色が付くまで | Reload Windowが必要 |
| editor.experimentalGpuAcceleration | エディタの描画をDOMではなくGPUで行う | 重い画面のスクロール | その場で切り替わる |

WebAssembly（Wasm）は、ブラウザなどの中で高速に動く、機械語に近い形式のプログラムです。

## ① WebAssembly版のハイライト

VS Codeのコードの色付けは「vscode-textmate」が担当しています。1.149では、これをRustに移植してWebAssemblyにした版を選べます。リリースノートでは、色は従来と同じまま、多くの言語で2〜3倍速く、1行あたりのメモリは約半分とされています。

筆者が採用時のプルリクエストから拾った数字（Apple M5 Pro搭載Macでの測定）では、8言語・8ファイルの全行の色付けが35.7秒から18.8秒、20万行のtypescript.jsのハイライト状態のメモリが約130MBから約70MBに減りました。言語ごとの伸びはCSSが1.3倍、C++が1.5倍、Rustが3.1倍と差があります。

有効にする手順は次の通りです。

```json
{
  "editor.textMateWebAssembly": true
}
```

1. 設定画面（Ctrl+,）で「editor.textMateWebAssembly」を検索してチェックを入れる（またはsettings.jsonに上記を書く）
2. コマンドパレットから「Developer: Reload Window」を実行する（起動時に1回だけ読まれる設定のため）
3. Outputパネルで「Window」を選び、`[TextMate] using the WebAssembly build of vscode-textmate` と出ていれば有効

## ② GPUレンダリング

普段のエディタはDOM（HTMLの要素）で描かれていて、1行が長いほど要素が増えます。GPUレンダリングは、この描画をGPUに任せる仕組みです。

公式は「普通のファイルでは体感は変わらない」と最初に断っています。変わるのは1フレームあたりの仕事量で、MacBook Pro（M5 Pro）での測定では、通常ファイルのスクロールでCPU時間が27%減、長い行を折り返さずにスクロールする場面で57%減でした。細かいコードを敷き詰めた画面でスクロールバーをドラッグすると、68fpsが115fpsに上がったといいます。

```json
{
  "editor.experimentalGpuAcceleration": "on"
}
```

設定はoff（既定）・on・editorViewの3つから選べ、再読み込みなしでその場で切り替わります。描画に失敗したウィンドウは、再読み込みするまでDOM描画に戻ります。

## 試す前の注意点

筆者によると、GPU描画にはリリース直後から次のような報告が出ていました。

- 文字がにじむ（ClearTypeではなくグレースケールで描かれていた）
- 日本語・中国語と英数字が混ざる行で、文字がカーソルや選択範囲とずれる
- Jupyterノートブックのコードセルで表示が崩れる

この3件は12月4日のInsiders版（先行版）で修正済みですが、Stableの1.149.0にはまだ入っていません。日本語をよく書く人は、Insidersで試すか次のStableを待つのが安心だとしています。元に戻すときは、2つの設定をfalse/offにし、ハイライトのほうはReload Windowも忘れずに行います。

## 読みどころ

「大きいファイルで色が付くまでが遅いならWebAssembly版、長い行のスクロールが重いならGPU描画」という使い分けが明快です。筆者は、VS Codeが重い原因は拡張機能やファイル監視にあることも多いので、まずProcess Explorerなどで「測ってから」新しい設定を試すよう勧めています。
