---
title: "【実践】Reactの「useEffect」をLintで禁止したmicroCMS　47か所を棚卸しし、本当に必要だったのは7種類だけ　Zenn"
summary: "ヘッドレスCMS「microCMS」の開発者が、扱いの難しいReactの「useEffect」を、人間にもAIエージェントにも直接使わせないようLintで禁止した取り組みをZennで紹介しました。既存の47か所を分類したところ大半は不要で、残りは用途を絞った7つの共通フック・コンポーネントに閉じ込めています。"
points:
  - "ルールファイルで注意しても、AIは既存コードを真似てuseEffectを増やしてしまった"
  - "不要な使い方はレンダー中の計算、CSSの@starting-style、useSyncExternalStore、loaderなどに置き換え"
  - "OxLintのno-restricted-importsで直接importを禁止し、エラー文に代わりのフック名を書いてAIの道しるべに"
category: frontend
sourceName: "Zenn（microCMS）"
sourceUrl: "https://zenn.dev/microcms/articles/b46c5028f73452"
publishedAt: "2026-12-11T07:30:00+09:00"
---
この記事は、ヘッドレスCMS（記事などの中身をAPIで配る管理システム）「microCMS」のプロダクトエンジニア、でぃーすけ氏がZennに書いた実践レポートの紹介です。Reactの「useEffect」は、画面の描画のあとに外部との同期などの「副作用」を実行するための機能ですが、正しく使うには判断が難しく、人間もAIもつまずきやすいことで知られています。

## きっかけ

microCMSでは管理画面にReactを使っています。以前からルールファイルやエージェント用の手順書（SKILL）を、React公式の「You Might Not Need an Effect（そのエフェクトは不要かも）」に基づいて整えていましたが、コードにuseEffectが残っていると、AIエージェントはそれを真似て新しいuseEffectを増やしてしまったといいます。既存のLintルール（コードの書き方を自動で検査する仕組み）でもある程度は防げたものの、useRefと組み合わせた命令的なコードが生まれやすく、レビューでの指摘が続いていました。

そこで、Lauren Tan氏の講演で紹介された「プロダクトのコードではuseEffectを禁止し、限られたAPIの中だけで許可する」という考え方を、既存のReactアプリに取り入れることにしました。

## 手順1：既存の47か所を分類する

まず全47か所のuseEffectを、ブラウザーAPIの購読、非Reactウィジェットの操作、画面表示時に一度だけの処理、タイマー、そもそも不要なアンチパターンなどに分けました。汎用的な「useOnMount」のようなフックは、名前を変えただけでアンチパターンを残すことになるため作らない、と決めています。

## 手順2：不要なuseEffectを消す

調べると大半はuseEffect自体が不要で、次のように置き換えました。

- **propsやstateから計算できる値**：useEffect＋setStateをやめ、レンダー中に計算（重い計算だけuseMemo）
- **マウント時のフェードイン**：CSSの`@starting-style`（最初のフレームのスタイルを決める書き方）で実現
- **window.matchMediaなどの購読**：`useSyncExternalStore`に移行。初回から正しい値を読め、無駄な再描画やチラつきも防げた
- **データ取得**：独自実装をやめ、TanStack Queryにそろえた
- **SAMLコールバックや招待検証など一度だけの処理**：React Routerの`loader`に移した
- **UIの開閉に伴う処理やDOM操作**：イベントハンドラーやcallback refへ

## 手順3：必要なものを7つに閉じ込め、Lintで禁止

最終的に本当に必要だったのは、useEventListener、useMutationObserver、useTimeout、useInterval、useExternalConnection、useWriteLocalStorage、ToastOnMountの7種類だけでした。共通フック内ではReact 19の`useEffectEvent`を使い、呼び出し側でuseCallbackを強制しない工夫もしています。

そのうえでOxLintの`eslint/no-restricted-imports`で、`react`からの`useEffect`のimportを禁止し、7つのファイルだけ`overrides`で許可しました。エラーメッセージに「代わりにこのフックを使う」と書いておくことで、AIエージェントがLintエラーから正しい手段を選べるようにしています。

## 筆者の考え

著者は、プロンプトやルールファイルで「こう書かないで」と頼む方法は守られるとは限らず、コンテキスト（AIが一度に読める情報量）も圧迫すると指摘します。アンチパターンを1つずつLintで潰すより、「useEffect自体を禁止して安全な部品だけ渡す」ホワイトリスト方式のほうがはるかに安全だった、とまとめています。今後は、エージェントが間違えにくい書き方しかできないフレームワークが選ばれやすくなるだろう、という見方も示しています。
