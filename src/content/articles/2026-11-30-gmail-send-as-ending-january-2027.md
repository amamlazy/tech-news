---
title: "Gmailの「別のアドレスから送信」が2027年1月に終了　独自ドメインをGmailで使う人への4つの選択肢"
summary: "Gmailは2027年1月に、Googleがホストしていないメールアドレスを差出人にできる「Send as（他のアドレスからメールを送信）」機能を終了します。Cloudflare Email Routingで独自ドメインのメールをGmailに転送している人向けに、何が使えなくなり、どう乗り換えればよいかを整理したガイドがHacker Newsで話題になりました。"
points:
  - "終了するのは他社アドレスのSend as、Gmailify、POPでの他アカウントのメール取得の3つ"
  - "Gmailへの転送、IMAPでの利用、Gmail・Workspaceのアドレスでの「Send as」は引き続き使える"
  - "代替案はCloudflareのSMTP経由で送る、メールホスティングへ移す、Workspaceに切り替える、など4つ"
category: backend
sourceName: "emailfa.st"
sourceUrl: "https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing"
publishedAt: "2026-11-30T06:20:00+09:00"
---
Gmailの「Send as（他のアドレスからメールを送信）」は、Gmailの画面から、自分の独自ドメインなど別のアドレスを差出人にしてメールを送れる機能です。Cloudflare Email Routing（独自ドメイン宛てのメールを別のアドレスへ転送する無料サービス）と組み合わせ、「受信はGmailに転送、返信はGmailから独自ドメインで」という使い方をしている人は少なくありません。

## 何が変わるか

20以上のドメインをCloudflareで運用しているというTom Baker氏が11月27日に公開したガイドによると、Googleは2027年1月に、Googleがホストしていないアドレス向けの次の3機能を廃止します。

- **他社アドレスのSend as**（Web版Gmailとスマホアプリの両方）
- **Gmailify**（他社のメールにGmailの迷惑メールフィルターやラベルを適用する機能）
- **POPでの他アカウントのメール取得**

一方、Gmailへの自動転送、IMAPでのGmailの利用、他のGmailアドレスやGoogle Workspaceのエイリアスを差出人にするSend asは引き続き使えます。

## Cloudflare Email Routingの利用者は影響を受ける

ガイドは、Cloudflare Email Routingは転送するだけでメールボックスを持たないため、Gmailから見ると「他社のアドレス」になり、Send asが使えなくなると説明しています。smtp.gmail.comとアプリパスワードで送る設定にしていても同じです。転送は続くので受信はできますが、返信は@gmail.comのアドレスから出ていくことになります。

## 4つの選択肢

- **A. Gmailで読み、デスクトップのメールアプリからCloudflareのSMTPで送る**：変更が最も小さい。Cloudflare Email SendingのSMTPサーバー（smtp.mx.cloudflare.net、ポート465）を使う。誰にでも送るにはWorkers Paid（年60ドル）が必要
- **B. メールホスティングにドメインを移す**：Migadu、iCloud+、Fastmailなど。スマホアプリとIMAPが使える
- **C. Google Workspaceに切り替える**：Gmailの中でSend asを使い続けられる唯一の方法。年契約で1ユーザー84ドル
- **D. 自分のCloudflareアカウント内で動く受信箱を使う**：ドメインが多い人向け

## 気をつけるところ

ガイドは、CloudflareのSMTP用APIトークンは「パスワードと同じ扱いに」と注意しています。トークンを持っていれば、登録したすべてのドメインから送信できてしまうためです。また、Apple Mailでは1つのアカウントの送信がすべて同じSMTPサーバーを通るため、Gmailのアドレスからの送信まで拒否されることがあり、差出人ごとに送信サーバーを選べるThunderbirdの方が扱いやすいとしています。独自ドメインのメールをGmailで返信している人は、2027年1月までに移行先を決めておきましょう。
