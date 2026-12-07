---
title: "【ハンズオン】AIで動くE2Eテスト「e2e」をClaude Codeのサブスクで動かす方法　ACP経由ならAPIキー不要、設定は1行"
summary: "Ubieのtsuemura氏がZennで、AIエージェントがブラウザを操作するE2Eテストのフレームワーク「e2e」を、Claude Codeのサブスクリプションのまま動かす手順を紹介しました。エディタとAIエージェントをつなぐ共通規格「ACP」を経由させることで、テストコードはそのまま、パッケージを入れて設定ファイルに1行足すだけで使えます。"
points:
  - "npm install -D @e2e-dev/acp @agentclientprotocol/claude-agent-acp で準備"
  - "e2e.config.ts のagentsに claudeCode({ model: 'sonnet' }) を指定し、npx e2e run で実行"
  - "秘密情報は E2E_SECRET_* か E2E_USER_* に置く。ほかの環境変数はClaude Codeから見える"
category: frontend
sourceName: "Zenn（Ubie テックブログ）"
sourceUrl: "https://zenn.dev/ubie_dev/articles/ec5badae9082af"
publishedAt: "2026-12-08T04:50:00+09:00"
---
この記事は、Ubieのtsuemura氏がZennに投稿したハンズオン記事の紹介です。E2E（エンドツーエンド）テストとは、実際にブラウザでアプリを操作して、利用者の目線で最初から最後まで正しく動くかを確かめるテストのことです。「e2e」は、その操作の一部をAIエージェントに任せられるテストフレームワークです。

## なぜひと工夫が要るのか

`npx e2e init` でセットアップすると、AIの接続先としてVercel AI Gateway、OpenRouter、ChatGPT Plus/Pro、GitHub Copilotなどが選べますが、Claude Codeはありません。筆者によると、Claudeのサブスクリプションは外部のエージェントの仕組みから直接使えないためです。

そこで使うのが「ACP（Agent Client Protocol）」です。ACPは、エディタやターミナルからAIコーディングエージェントを呼び出すためのオープンな規格で、エディタ「Zed」から生まれました。コードの補完などに使われるLSPの「エージェント版」と考えるとわかりやすいと筆者は説明します。e2eはZedと同じようにACPのクライアントとしてClaude Codeを起動するので、認証はClaude Code自身のログインで済み、e2e側にAPIキーを設定する必要はありません。

## 手順

1. `npx e2e init` のモデル選択で「Skip for now」を選ぶ（AIを使わないテストから始め、モデルは後で足す扱い）
2. ACP用のパッケージとClaude Code用のアダプターを入れる

```bash
npm install -D @e2e-dev/acp @agentclientprotocol/claude-agent-acp
```

3. `e2e.config.ts` でClaude Codeを実行役に指定する

```ts
import type { E2EConfig } from 'e2e';
import { web } from '@e2e-dev/web';
import { claudeCode } from '@e2e-dev/acp';

export default {
  targets: [{ engine: web(), app: { url: 'http://localhost:3000' } }],
  agents: { default: { executor: claudeCode({ model: 'sonnet' }) } },
} satisfies E2EConfig;
```

4. いつもどおり `npx e2e run` で実行する

`model` を省くとClaude Codeの既定のモデルが使われ、使えないモデルを指定するとエラーに使えるモデルの一覧が表示されます。Codex向けには `codex()` も用意されています。

## 注意点

- ACPでは「モデル」ではなく、手元のコーディングエージェントそのものを呼び出す。エージェントはシェルやファイル操作の道具も持っているため、e2eはそれらを無効にして画面操作用の道具だけを使えるようにしている。万一呼ばれると `POLICY_DENIED` エラーで失敗する可能性がある
- Claude Codeのプロセスには、`E2E_SECRET_*` と `E2E_USER_*` 以外の環境変数がそのまま渡る。`process.env.API_KEY` のように別の変数から秘密情報を読むと、Claude Codeから元の値が見えてしまうので、秘密情報は `E2E_SECRET_*` か `E2E_USER_*` に置く

社内でClaudeしか使えない環境でも、AIを使ったE2Eテストを試せる実践的な手順です。特に2つ目の環境変数の注意は、AIエージェントをCIに組み込むとき全般に当てはまる落とし穴です。
