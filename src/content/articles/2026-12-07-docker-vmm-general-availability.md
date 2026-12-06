---
title: "Docker Desktopの独自仮想化「Docker VMM」が正式版に　使い終わったメモリを自動で返し、ファイル操作はWSL 2の最大19.5倍速"
summary: "Dockerは、Docker Desktopでコンテナーを動かすための独自の仮想化基盤「Docker VMM」を一般提供しました。コンテナーの処理が終わるとメモリをPCに返す仕組みや、手元のフォルダーを共有したときのファイル操作の高速化が特徴で、今後は新規インストールの既定に順次切り替わります。"
points:
  - "Windows（x86）、macOS、LinuxのDocker Desktop 4.101以降で使える"
  - "Windowsでの共有フォルダー上のコード検索は、Docker社の計測でWSL 2比19.5倍、Hyper-V比7.0倍速い"
  - "既存ユーザーは今のまま。WSL 2やHyper-Vなど従来の仕組みも引き続きサポートされる"
category: backend
sourceName: "窓の杜"
sourceUrl: "https://forest.watch.impress.co.jp/docs/news/2161830.html"
publishedAt: "2026-12-07T05:30:00+09:00"
---
Dockerは、アプリとその動作環境を「コンテナー」という箱にまとめて、どのPCでも同じように動かせるようにする仕組みです。Docker Desktopは、それをWindowsやMacで手軽に使えるようにしたアプリで、裏側では仮想マシン（PCの中に作るもう1台のPC）を動かしています。

## 何が変わったか

窓の杜によると、米Dockerは12月1日（現地時間）、独自の仮想化基盤「Docker VMM」の一般提供（GA）を発表しました。これまでDocker Desktopは、OSごとに次の仕組みを使ってきました。

- Windows：WSL 2、Hyper-V
- macOS：Apple Virtualization framework
- Linux：QEMU

Docker VMMは、これらに代わってDocker社が一から作った、コンテナー向けに最適化した仮想化基盤です。

## 3つの特徴

- メモリを自動で返す：コンテナーの実行中に増えたメモリを、処理が終わるとPC側（ホストOS）に返す。Windowsでは、Hyper-Vは隔離性が高い代わりに確保したメモリを持ち続け、WSL 2はメモリを返せる代わりに隔離性が劣っていた。Docker VMMはその両立を目指した
- 共有フォルダーのファイル操作が速い：PCのプロジェクトフォルダーをコンテナーと共有する「バインドマウント」で、大きなリポジトリを開いた直後のコード検索が、WindowsではWSL 2の19.5倍、Hyper-Vの7.0倍速かった。小さなファイルを大量に作る・読む・消す処理（依存パッケージのインストールなど）も、WSL 2の4.6倍、Hyper-Vの6.4倍速かったという（いずれもDocker社の計測）
- コンテナー内部のディスクも高速化：データベースや検索、イメージのビルドなどで性能向上が期待できる

## 使うための条件

- Windows：x64環境で、「Windows ハイパーバイザー プラットフォーム」と「仮想マシン プラットフォーム」を有効にする
- Mac：Appleシリコン搭載機
- Linux：Docker Desktop 4.98以降とKVM（Linuxの仮想化機能）へのアクセス

今後、Docker Desktopを新しくインストールしたときの既定が順次Docker VMMに切り替わります。既存のユーザーは今の設定のままで、従来の仕組みも引き続き使えます。

## 現場で見るところ

「Docker Desktopを動かしているとPCのメモリが足りなくなる」「Windowsでnpm installが遅い」といった悩みを持つ人には試す価値があります。チームで開発環境をそろえている場合は、全員を一斉に切り替える前に、数人で手元のプロジェクトの速さと安定性を比べておくと安心です。
