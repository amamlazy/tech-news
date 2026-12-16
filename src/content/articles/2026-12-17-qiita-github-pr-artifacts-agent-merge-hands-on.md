---
title: "GitHubの新機能「PR artifacts」と「Agent Merge」を実際に試した　証跡付きレビューの手順と落とし穴"
summary: "エンジニアのロホマン シャヒン氏がQiitaで、GitHubの新機能「Pull request artifacts」とCopilotの「Agent Merge」を実際のリポジトリで試したハンズオンレポートを公開しました。コマンドの使い方から、画像が壊れる・CIが止まるといった注意点までまとめています。"
points:
  - "gh拡張「gh pr-artifact」でMarkdownやHTMLの資料を公開でき、同じ名前で出し直すと版が上がる"
  - "新しいコミットを積むと資料は古いコミットにひも付いたままで、edit --body-fileを使うと画像が壊れた"
  - "Agent Mergeはレビュー指摘や単純なCI失敗を数分で直したが、判断が必要な失敗は直さず報告した"
category: frontend
sourceName: "Qiita"
sourceUrl: "https://qiita.com/shahin0809/items/9e0bf9daed8d313f064d"
publishedAt: "2026-12-17T06:30:00+09:00"
---
この記事は、エンジニアのロホマン シャヒン氏がQiitaのアドベントカレンダー向けに書いたハンズオン（実際に手を動かして試した）レポートです。GitHubが12月15日に出した2つの新機能を、非公開のデモ用リポジトリで12月16日に実際に動かした結果をまとめています。

## 試した2つの機能

- **Pull request artifacts**（パブリックプレビュー）：プルリクエスト（変更の提案）に「Artifacts」タブができ、スクリーンショットや動画、HTMLレポートなどの「証跡」を置ける
- **Agent Merge in the cloud**：レビューでの指摘やCI（自動テスト）の失敗などを、AIのCopilotがプルリクエスト上で直してくれる

シャヒン氏は、前者を「見せる」側、後者を「進める」側と整理し、どちらも最後は人がレビューする前提で、その手前の負担を減らす機能だと位置づけています。

## PR artifactsの使い方

有効化は、GitHub右上のプロフィール画像から「Feature preview」を開き、「Pull Request Artifacts」をオンにしてページを再読み込みします。資料の公開方法は、REST API、GitHub CLIの拡張、GitHub MCP Server（AIエージェントがGitHubを操作するための接続口）の3つが案内されています。記事ではCLI拡張を使いました。

```bash
gh extension install github/gh-pr-artifact

gh pr-artifact publish PULL-REQUEST-URL \
  --name ui-walkthrough --body-file report.md \
  --attach ./screenshots/before.png \
  --attach ./screenshots/after.png
```

Markdownに変更前後の画像を書き、`--attach`で画像ファイルを1つずつ渡すと、Artifactsタブに画像付きで表示されました。同じ名前でもう一度公開すると、資料が増えるのではなく「Version 2」に更新され、履歴も残ります。

## つまずいたポイント

- **HTMLの資料**：開くとまずソースコードが表示され、目のアイコンでプレビューに切り替える。`<script>`タグで書いたボタンは動かず、インラインの`onclick`は動いた
- **新しいコミットを積んだあと**：資料は古いコミットにひも付いたままになり、既定の一覧は空、タブでは「Outdated」と表示される
- **ひも付け直しの失敗**：`gh pr-artifact edit ... --body-file report.md --commit ...`で付け直したところ、本文が丸ごと置き換わり、画像のパスが元のローカルパスに戻って表示されなくなった。ひも付けだけ変えるなら`--commit`だけを指定するのが安全そうだとしています（この形は未検証）
- **名前の付け方**：数字だけの名前は、editやdeleteで資料番号と誤解されるので避ける

AIエージェントに公開させる方法として、`gh skill install github/gh-pr-artifact`で入るスキルも試し、42秒・14クレジットで差分に合った資料が公開されたと報告しています。

## Agent Mergeの実測

- 人のレビューコメントに反応し、約2分で修正コミットをpush
- 直し方が1つに決まるタイプミスによるCI失敗は、約1分で1行だけ修正（テストには触らない）
- 直し方が決まらないCI失敗は直さずに「人の判断が必要」と報告。それでも15.8クレジットを消費し、画面上は「finished」と表示
- Copilotがpushしたあとのワークフローは、既定では承認待ちになり、「Approve workflows to run」を押すまで動かない

## 読みどころ

公式ドキュメントにある「どのコミットを評価したレポートか、読む前に確認する」という注意が、AIがpushを重ねるプルリクエストでは特に効いてくる、という指摘が実践的です。導入前に、資料とコミットのひも付けやクレジット消費の動きを把握しておくのに役立つレポートです。
