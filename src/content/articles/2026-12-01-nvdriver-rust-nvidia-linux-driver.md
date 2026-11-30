---
title: "NVIDIA GPU用のLinuxドライバーをRustで一から作った「nvdriver」が話題　公式の代わりに差し替え可能とうたう"
summary: "NVIDIA製GPU向けのLinuxカーネルドライバーを、NVIDIAのコードを使わずRustで書き起こしたオープンソースの「nvdriver」がGitHubで公開され、Hacker Newsで700ポイント超を集めています。CUDAやPyTorchなどをそのまま動かせ、公式ドライバーが製品ごとに制限している機能も解放するとうたっています。"
points:
  - "NVIDIAのユーザー空間ソフト（CUDA、PyTorch、nvidia-smiなど）を改変せずに使える差し替え用と説明"
  - "Tesla V100ではメモリクロックを上げ、帯域が約26%向上したとする測定結果を掲載"
  - "Maxwell世代から最新のBlackwell・Rubinまで1つのドライバーで対応するとしている"
category: gadget
sourceName: "GitHub（QuixiAI/nvdriver）"
sourceUrl: "https://github.com/QuixiAI/nvdriver"
publishedAt: "2026-12-01T06:45:00+09:00"
---
GPU（画像処理装置）は、今ではAIの計算に欠かせない部品です。LinuxでNVIDIAのGPUを使うには、OSの中心部（カーネル）で動く「ドライバー」が必要で、これまでは主にNVIDIA自身が配るドライバーが使われてきました。「nvdriver」は、それを有志がプログラミング言語Rustで独自に書き直したものです。

## どんなものか

GitHubの説明によると、nvdriverは「クリーンルーム」（NVIDIAの非公開コードを見ずに一から作る手法）で開発された、NVIDIA GPU用のLinuxカーネルドライバーです。公式のカーネルドライバーの代わりにそのまま差し替えて使うことを目指しています。

- CUDA、PyTorch、cuDNN、NCCL、llama.cpp、nvidia-smi、動画のエンコード/デコード機能などを、改変せずに動かせるとしている
- Maxwell、Pascal、Volta世代から、Turing、Ampere、Hopper、Ada Lovelace、Blackwell、Rubinまで1つのドライバーで対応するとうたう
- x86_64に加え、ARM64のPCIeボードでも動くようビルドできる
- 温度や消費電力、使用率などを、Linux標準の監視の仕組み（hwmon）でも見られる

## 「制限の解放」と性能

nvdriverは、公式ドライバーが製品のグレードによってかけている機能の制限を外すと説明しています。GPU同士の直接転送（P2P）やResizable BARの既定有効化などが挙げられています。

8枚のTesla V100（データセンター向けGPU）での検証結果も載っており、メモリ（HBM2）のクロックを標準の877.5MHzから1107MHzへ上げることで、メモリ帯域が約26%向上したとしています。CUDAの互換性テスト77項目すべてに合格したとも書かれています。

## 試す前に

Hacker Newsでは728ポイントを集め、大きな関心を呼んでいます。一方で、メモリのクロックを上げるのは一種のオーバークロックで、NVIDIAの公式サポートの対象外になります。カーネルドライバーの不具合はOS全体の停止につながることもあるため、試すなら本番機ではなく検証用のマシンで、という前提で見ておくのが安全です。
