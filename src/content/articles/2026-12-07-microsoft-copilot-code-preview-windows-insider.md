---
title: "Microsoft「Copilot Code」をWindows Insiderに先行提供　作りたいものを説明するだけでAIがアプリを作る"
summary: "Microsoftは、Windows版「Copilot」アプリの新機能「Copilot Code」のプレビューを、Windows Insider Programの参加者向けに提供し始めました。プログラミング経験がなくても、作りたいものを言葉で説明するとAIがアプリやスクリプトを作り、画面上でプレビューしながら直していけます。"
points:
  - "動作モードは、随時指示するInteractive、先に方針を見せるPlan、少ない中断で進めるAutomaticの3つ"
  - "AnthropicやOpenAIのモデルを選ぶか、Autoに任せられる。GitHubアカウントをつないで既存プロジェクトも扱える"
  - "利用にはMicrosoft 365 PremiumかProが必要で、今は米国とカナダのみ。初回に約300MBをダウンロード"
category: ai
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/news/2162295.html"
publishedAt: "2026-12-07T05:50:00+09:00"
---
Copilotは、MicrosoftがWindowsやOfficeに組み込んでいるAIアシスタントです。今回の「Copilot Code」は、11月の「Microsoft Ignite 2026」で発表されていた、Windows版Copilotアプリの新しい機能です。Windows Insider Programは、開発中のWindowsの機能を一般公開より先に試せるプログラムです。

## 何ができるか

窓の杜によると、Microsoftは12月4日（現地時間）、Copilot Codeのプレビューを公開しました。アプリ左上のタブで「Home」と「Code」を切り替えて使います。簡単な質問や調べもの、文書作りはHome、本格的なアプリやスクリプトを作りたいときはCodeを選びます。

良いコードを作ってもらうコツは、「どう作るか」ではなく「何を、誰のために作りたいか」を伝えることだといいます。必要に応じてCopilot Code側から質問が返ってくるので、答えたり選択肢を選んだりしながら作業が進みます。

動作モードは3つです。

- Interactive（既定）：作業しながら随時指示を出せる
- Plan：変更を加える前に方針を示し、確認を求める
- Automatic：はっきりしたタスクを、少ない中断で進める（承認の設定はそのまま適用される）

## 主な機能

- 対応するWebサイトやアプリなら、作業中にライブプレビューが表示され、ワンクリックでコードも見られる。前のバージョンに戻すこともできる
- 表計算ファイル、CSV、PDF、画像、プレゼン資料を添付したり、PC上のフォルダーを開いたりして、手元の資料をもとにアプリやダッシュボードを作れる
- 使うAIモデルは、AnthropicやOpenAIのものから選ぶか、「Auto」に任せられる
- プロジェクトは会話と一緒にPCに保存され、あとから開き直せる
- GitHubアカウントをつなげば、既存のプロジェクトで作業したり、GitHub上で変更を提案させたりできる（任意）

## 使うための条件

- Microsoft StoreでCopilotアプリをv157.0.4341.60以降に更新する
- Microsoft 365 Premium（月額3,200円）またはMicrosoft 365 Pro（月額16,000円）を契約した個人用Microsoftアカウントでサインインする
- 現時点では米国とカナダのみ

初めて開くときに約300MBのファイルがダウンロードされます。AIの利用枠を消費し、ChatやCoworkの会話は今のところ引き継がれません。今後数週間でより多くのユーザーに広げる予定です。

## 現場で見るところ

エンジニアでない同僚が、自分で小さな業務ツールを作れるようになる流れの一つです。日本で使えるようになったときに備えて、社内で「誰が作ったツールを、どこまで業務で使ってよいか」のルールを考えておくと混乱を防げます。
