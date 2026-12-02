---
title: "なぜReactの公式ドキュメントにHTML要素が載っているのか　uhyo氏が解説する「Reactがimgやscriptに足している独自の挙動」"
summary: "Reactの公式ドキュメントにはdivやimgなどのHTML要素のページがありますが、それはReactがHTML要素に独自の機能や特別な動きを足しているからだ、とuhyo氏がQiitaで解説しました。画像の自動プリロードやimgのサスペンドなどの例を挙げ、これがReactなりの「宣言的UI」の進め方だと論じています。"
points:
  - "SSRでimgを描くと、head内に画像をプリロードするlink要素が自動で出力される"
  - "ただしloading=\"lazy\"やfetchPriority=\"low\"があればプリロードしない。使い方から意図を読み取る"
  - "ViewTransitionの中では、画像の読み込みが終わるまでimgがサスペンドし、中途半端な表示を防ぐ"
category: frontend
sourceName: "Qiita（uhyo）"
sourceUrl: "https://qiita.com/uhyo/items/5c9a240f4c6256188090"
publishedAt: "2026-12-03T05:40:00+09:00"
---
これは、TypeScriptやReactの解説で知られるuhyo氏が、カオナビのアドベントカレンダー向けにQiitaに書いた解説記事です。Reactは、Webの画面（UI）を部品に分けて作るための、Meta発のJavaScriptライブラリです。

## Reactのドキュメントには「ブラウザコンポーネント」が載っている

Reactの公式ドキュメントには、useStateのようなReactの機能だけでなく、HTMLやSVGの要素も「ブラウザコンポーネント」として載っています。その理由は、一部のHTML要素に、素のHTMLにはないReact特有の挙動があるからだ、というのが筆者の答えです。

たとえば、すべての要素に共通する children、dangerouslySetInnerHTML、ref はHTMLにはありませんし、style にオブジェクトを渡せるのもReact特有です。form の action に関数を渡せる機能（React 19）のような、要素ごとの追加もあります。

## 追加props以外の独自の挙動

- **画像の自動プリロード**：サーバー側でReactを描画（SSRやSSG）すると、ページ内のimgに合わせて、head内に画像を先読みするlink要素が自動で作られる。ただし、loading="lazy"（見えるまで読み込みを遅らせる）やfetchPriority="low"（優先度を下げる）が付いたimgでは作られない
- **imgのサスペンド**：ViewTransition（画面切り替えのアニメーション用の部品）の中にあるimgは、画像の読み込みが終わるまでSuspenseの「読み込み中」表示を続ける。ViewTransitionがないときは従来どおりで、後方互換のためのオプトインと考えられる
- **script**：asyncとsrcを両方持つscriptは、head内に移され、重複も取り除かれる

```jsx
// SSRでこう書くと…
<img src="me.png" alt="私" />
// head内にこれが自動で出力される
<link rel="preload" as="image" href="me.png" />
```

## 筆者の主張：これがReactの「宣言的UI」

宣言的UIとは、「どう表示したいか」を書けば、細かな更新はライブラリが行う作り方です。筆者は、Reactが既存のHTMLの書き方を開発者の「宣言」と見なし、そこから意図を読み取って自動で最適化を入れている点に注目します。明示的に「プリロードせよ」と命じるAPIがあるのではなく、imgの使われ方から判断するのがポイントです。こうした特別な挙動は、Async Reactの考え方が打ち出されたReact 19以降に増えた印象があり、「誰が書いてもデフォルトで良いUX」という理想に向かっている表れではないか、と筆者はまとめています。
