---
title: "M4 Macで動くLinux「Gravity Linux」のアルファ版が公開　Vulkan 1.4対応でELDEN RINGも動作"
summary: "Asahi Linuxから派生したApple Silicon Mac向けLinux「Gravity Linux」が、M4搭載MacとMacBook Neo向けのアルファ版を公開しました。GPUドライバーがVulkan 1.4に対応し、M4 Mac miniでELDEN RINGが1080pで40〜45fps前後で動いたとしています。"
points:
  - "KDE・GNOME・Swayから選べ、USB-Cでの外部モニター出力や刷新したオーディオにも対応"
  - "Windows向けゲームはWine、DXVK、FEXなど複数の変換層を通すが、ドライバー最適化で従来比2倍超の性能"
  - "指紋センサー非対応、消費電力がmacOSより多いなどアルファ版ならではの制限あり"
category: gadget
sourceName: "GIGAZINE"
sourceUrl: "https://gigazine.net/news/20261216-gravity-linux-m4-release/"
publishedAt: "2026-12-16T07:48:00+09:00"
---
Gravity Linuxは、Apple独自チップ（Apple Silicon）を積んだMacでLinuxを動かすことを目指すオープンソースのプロジェクトです。同じ目的の「Asahi Linux」から枝分かれ（フォーク）して、独自に開発を進めています。

## アルファ版の主な内容

GIGAZINEによると、Gravity LinuxはM4シリーズ搭載MacとMacBook Neo向けのアルファ版（初期の試用版）を公開しました。主な機能は次の通りです。

- **M4クラスのMacとMacBook Neoに対応**：デスクトップ環境はKDE、GNOME、Swayから選べる
- **Vulkan 1.4とDirect3D 12に対応**：Vulkanは3D描画のための共通規格で、大作（AAA）ゲームが遊べるようになった
- **外部モニター**：USB-Cポート経由の出力に対応
- **オーディオの刷新**：macOSの音声処理を解析して作ったデーモン「beatdropd」と、作り直したカーネルドライバーで音質を改善
- **GUIインストーラー**：Swiftでゼロから作った、画面操作でもテキスト操作でも使えるインストーラー

動作確認済みなのは、M4 Max搭載16インチMacBook Pro、13インチM4 MacBook Air、M4 Mac mini、MacBook Neo（以上コアチーム確認）、15インチM4 MacBook AirとM4 Pro Mac mini（コミュニティ確認）です。

## ゲームはどのくらい動くのか

テストでは、多くの最新AAAゲームが十分な速度で動いたとしています。たとえばELDEN RINGはM4 Mac miniで1080p解像度、40〜45fps前後で安定して動作しました。メモリ8GBのMacBook Neoでも、軽いゲームなら遊べるそうです。

Windows用・x86用のゲームを動かすには、Windows→Linux（Wine）、DirectX→Vulkan（DXVK、vkd3d-proton）、x86-64→ARM64（FEX）といった複数の変換層を通す必要があり、その分性能が落ちます。それでもApple Siliconの性能とドライバーの最適化によって、従来のドライバーと比べ2倍以上の性能向上を達成したとしています。

## 制限事項

アルファ版のため、指紋センサーは未対応（M5 Airでは動作確認済み）、MacBook Neoでは6GHz帯のWi-Fiが不安定になることがある、HDR表示が不安定な場合がある、消費電力がmacOSよりやや多い、といった制限があります。

## 今後の予定

M5は解析がすでに終わっており、13インチM5 MacBook Air向けのアルファ版はmacOS 27.3のリリース後に予定されています。また、LLMを活用して、Linux本体に取り込んでもらえる品質のコードを書くことにも力を入れているとしています。
