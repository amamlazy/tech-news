---
title: "【やってみた】pingはもうsetuidされていないし、raw socketも使っていない　Linuxの「pingソケット」を確かめた検証記事"
summary: "Linuxでおなじみの疎通確認コマンド「ping」について、特権を持つsetuidも、特権が必要なraw socketも使わずに動いていることを、かりやみつるさんが実際にコマンドを動かして確かめています。2011年に追加された「pingソケット」という仕組みが使われていました。"
points:
  - "AlmaLinux 9のpingには、setuidもCapabilityも付いていなかったが、一般ユーザーでも普通に動いた"
  - "straceで見ると、raw socketではなく「SOCK_DGRAM」と「IPPROTO_ICMP」の組み合わせ、つまりpingソケットを使っていた"
  - "pingソケットはICMP Echoだけができるソケットで、使えるグループの範囲はsystemdの設定で全員に広げられている"
  - "Ubuntu 26.04のpingにはcap_net_rawが付いているが、普段は使われておらず、pingソケットが使えないときの保険だった"
category: backend
sourceName: "Zenn"
sourceUrl: "https://zenn.dev/kariya_mitsuru/articles/7c3e9a51d0b264"
publishedAt: "2026-12-28T07:50:00+09:00"
---

「ping」は、ネットワークの相手に小さなデータを送り、返事が返ってくるかを確かめるコマンドです。この記事は、かりやみつるさんによる、pingが今のLinuxでどう動いているかを確かめた検証（やってみた）記事です。確認には、WSL2（Windows上でLinuxを動かす仕組み）のUbuntu 26.04とAlmaLinux 9を使っています。

## きっかけ

pingは、setuid（実行した人ではなく、ファイルの持ち主の権限で動く設定）が付いたプログラムの代表格として知られてきました。ICMP（pingで使う通信）を送るにはraw socket（ネットワークのパケットを直接扱う仕組み）が必要で、raw socketを使うには特権が必要なので、pingにsetuidが付いている、という説明です。

著者は、今はsetuidではなくCapability（特権を細かく分けた権限）の「CAP_NET_RAW」を付けている、というところまでは知識を更新していました。ところが、AlmaLinuxのpingには何も付いていないことに気づき、「じゃあなんで動いてんの？」と確かめることにしたそうです。

## 何が付いているのか

まずUbuntuでは、setuidは付いていないものの、`getcap` で見ると `cap_net_raw=ep` が付いていました。ちなみに、Ubuntu 26.04の `ls` はRust製のuutilsで、拡張属性が何か付いているとパーミッションの末尾に「+」が付くそうです。

一方、AlmaLinuxのpingには、setuidもCapabilityも何も付いていませんでした。それでも一般ユーザーがpingを打つと普通に返事が返ってきます。

## なぜ動くのか

著者は、こういうときはstrace（プログラムがOSに出した依頼を記録するツール）だとして、AlmaLinuxでpingがどんなソケットを作っているかを見ています。

```
$ strace -e trace=socket ping -c1 127.0.0.1
socket(AF_INET, SOCK_DGRAM, IPPROTO_ICMP) = 3
socket(AF_INET6, SOCK_DGRAM, IPPROTO_ICMPV6) = 4
socket(AF_INET, SOCK_DGRAM, IPPROTO_IP) = 5
```

SOCK_RAWはどこにもなく、代わりに「SOCK_DGRAM」と「IPPROTO_ICMP」という組み合わせがありました。これが「pingソケット」と呼ばれるもので、Linuxには2011年に追加された、ICMP Echoだけができるソケットです。raw socketと違い、受け取れるのは自分が送ったものへの応答だけで、CAP_NET_RAWも必要ありません。raw socketに特権が必要なのは、パケットを偽造したり他人あての応答をのぞき見したりできるからで、最初からpingしかできないソケットを用意すれば特権は要らない、という考え方です。著者は「特権を細かく分けるのではなく、そもそも特権を不要にする。かしこい」と書いています。

## 誰でも使えるわけではない

ただし、無条件に誰でも使えるわけではありません。`net.ipv4.ping_group_range` という設定で、pingソケットを使えるグループIDの範囲が決まっています。AlmaLinuxでもUbuntuでも、この値は「0 2147483647」で、実質全員が使えます。

カーネルの初期値は「1 0」で、最小値が最大値より大きいため、当てはまるグループがなく、誰も使えない設定です。範囲を広げているのはsystemdで、`/usr/lib/sysctl.d/50-default.conf` に設定がありました。つまり、AlmaLinuxのpingに何も付いていないのは、付ける必要がないからだった、というのが結論です。

## Ubuntuのcap_net_rawは何のためか

Ubuntuでもpingソケットは全員が使えます。Ubuntuのpingは `-v` を付けるとソケットの種類を表示するので確かめると、SOCK_DGRAM、つまりpingソケットを使っていました。cap_net_rawは付いているだけで使われていません。

pingのソースコードを見ると、まずpingソケットを作り、使えなかった場合（EACCES）にraw socketを作るようになっていました。そこで著者は、cap_net_rawはpingソケットが使えなかったときの保険ではないかと考えました。

確かめるため、新しいnetwork namespace（ネットワークの設定を分けた空間）を作り、その中でpingソケットが使えない状態を再現しています。Capabilityのないpingは、`/usr/bin/ping` をコピーするだけでCapabilityが外れるので、コピーして用意しました。

```
$ cp /usr/bin/ping ~/ping-nocap
$ sudo ip netns add t
$ sudo ip -n t link set lo up
$ sudo ip netns exec t sudo -u "$USER" ping -v -c1 127.0.0.1
```

この状態では、普通のpingはSOCK_RAWに切り替わって動きました。一方、Capabilityのないコピーのpingは「Operation not permitted」で失敗しました。普段は使われていないcap_net_rawが、pingソケットを使えないときの保険として働いていることが確かめられた形です。
