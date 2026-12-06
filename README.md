# PolyAquarium screensaver

ワイヤーフレームの魚が泳ぐ、Windows 10 / 11 用の3Dスクリーンセーバーです。5種類のカラーテーマと時計表示に対応しています。

A 3D wireframe fish screensaver for Windows 10 / 11, featuring five color themes and an optional digital clock.

[![Downloads](https://img.shields.io/github/downloads/juno-cloud/PolyAquarium/total)](https://github.com/juno-cloud/PolyAquarium/releases)

![PolyAquarium](images/cover.jpg)

## 特徴 ／ Features

- **軽量なローポリ3D描画**：494頂点・864三角形の手続き生成メッシュで、背骨のしなりやヒレの揺れをリアルタイムに描画します。
  Procedural 3D mesh (494 vertices, 864 triangles) with real-time spine undulation and fin animation.
- **5種類のテーマ＋ランダム切替**：好みに合わせてテーマを選択でき、起動ごとのランダム表示にも対応しています。
  Five color themes tailored for comfortable viewing, plus a Random option that picks a theme on each launch.
- **時計表示（ON / OFF）**：画面上部に時刻・日付・曜日を表示できます（魚のみ表示するOFFモードへ切替可能）。
  Optional time, date, and weekday display at the top of the screen (can be turned off).

## ダウンロード ／ Download

Windows用スクリーンセーバー（`.scr`）は **Lite版** と **通常版** の2種類があります（機能や見た目はどちらも同じです）。  
まずは容量の小さい **Lite版** から試してみてください。起動時に「`.NET` をインストールしますか？」といった案内が出た場合は、そのまま案内どおりインストールして使うこともできますし、よくわからない場合や追加インストールをしたくない場合は **通常版** をダウンロードしてください。

Two editions are available for Windows with identical features and visuals.  
Try the lightweight **Lite Edition** first. If Windows prompts you to install `.NET`, you can either follow the prompt to install it, or simply download the **Standard Edition** instead if you're unsure or prefer no extra setup.

- **[Lite版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.scr)** ／ **[Download Lite](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.scr)**（約 2 MB）
  - **まずはこれからお試しください。** PCに `.NET 8` 実行環境が入っていればそのまま動作します（未導入の場合はインストール案内が表示されます）。
  - **Try this one first.** Runs immediately if `.NET 8 Windows Desktop Runtime` is already on your PC (prompts to install if missing).

- **[通常版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.scr)** ／ **[Download Standard](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.scr)**（約 69 MB）
  - 実行環境（`.NET 8`）が最初から全部入った単一ファイル版です。Lite版で案内が出てよくわからない場合や、これ1つだけで動かしたい場合はこちらを使ってください。
  - All-in-one single-file build with the `.NET 8` runtime bundled. Use this if you want everything self-contained with no runtime prompt.

## インストール方法 ／ Installation

1. 上の「ダウンロード」から、まずは `PolyAquarium-Lite.scr`（Lite版）を保存します（うまく動かない・よくわからない場合は `PolyAquarium.scr`（通常版）を保存してください）。
   Download `PolyAquarium-Lite.scr` (Lite) first, or `PolyAquarium.scr` (Standard) if you prefer everything bundled.
2. ダウンロードした `.scr` ファイルを右クリックし、**「インストール」** を選択します（メニューに表示されない場合は `C:\Windows\System32` フォルダへコピーしてください）。
   Right-click the `.scr` file and select **Install** (or copy it into `C:\Windows\System32`).
3. 開いた「スクリーンセーバーの設定」画面で **「設定」** から好みを選び、待ち時間を指定して **「OK」** を押すと完了です（「プレビュー」ボタンでフルスクリーン動作確認ができます）。
   In the Screen Saver Settings window, adjust options via **Settings**, set your idle wait time, and click **OK**.

## テーマ一覧 ／ Themes

### Deep Navy（濃紺）

![Deep Navy](images/theme-deep-navy.png)

深海をイメージした濃紺グラデーション背景に、白系のワイヤーフレームを表示する標準テーマです。
Default theme with cool white wireframes over a dark navy gradient background.

### Cyber Mint（サイバーミント）

![Cyber Mint](images/theme-cyber-mint.png)

黒に近い暗色の背景に、ミントグリーンのワイヤーフレームを表示します。
Mint-green wireframes on a near-black background.

### Neon（ネオン）

![Neon](images/theme-neon.png)

紫〜青緑の多層グラデーション背景に、ピンク系の発光ワイヤーとグラデーション面を表示します。
Pink-glowing wireframes and gradient faces over a multi-layered purple and teal background.

### E-Ink（Eインク）

![E-Ink](images/theme-e-ink.png)

落ち着いた紙色の背景にダークグレーの線を描画する、発光なしのマットなテーマです。
Matte dark-ink lines on a soft paper-toned background with no glow.

### Game Boy（ゲームボーイ）

![Game Boy](images/theme-game-boy.png)

反射型モノクロ液晶の色味・残像風の影・表面の粒子感（グレイン）を再現したテーマです。
Reflective monochrome green LCD style with subtle line shadows and surface grain.

> ※画像はポモドーロモードの表示です。スクリーンセーバーにはポモドーロ機能はついていません。  
> Note: This screenshot shows Pomodoro mode; the screensaver does not include the Pomodoro feature.

## 設定項目 ／ Settings

Windowsの「スクリーンセーバーの設定」画面で **「設定（Settings）」** ボタンを押すと設定ダイアログが開きます。変更内容は保存され、次回起動時から反映されます。

Click **Settings** in the Windows Screen Saver Settings window to configure the options below. Changes are saved automatically.

### DESIGN

| 項目 / Option | 選択肢 / Values | 内容 / Description |
|---|---|---|
| **Theme** | Deep Navy / Cyber Mint / Neon / E-Ink / Game Boy / Random | カラーテーマの選択。`Random` を選ぶと起動ごとに5種からランダムで表示します。<br>Selects the color theme, or `Random` to pick one at random on each start. |
| **Type** | Goldfish | 魚の種類（現在は「金魚」のみ。今後追加予定）。<br>Fish species (currently goldfish only). |
| **Fish** | 1 / 2 / 3 / 5 | 泳ぐ魚の数。<br>Number of fish in the tank. |
| **Fill** | ON / OFF | 三角形メッシュの面塗りの切り替え。`OFF` にすると反対側のワイヤーまで透けて見えます。<br>`ON` fills/occludes mesh faces; `OFF` renders see-through wireframe lines only. |
| **Plants** | ON / OFF | 水草の表示切り替え。<br>Shows or hides the wireframe aquatic plants. |

### SYSTEM

| 項目 / Option | 選択肢 / Values | 内容 / Description |
|---|---|---|
| **Speed** | 0.5x / 1.0x / 1.5x | 魚の泳ぐ速度（標準は `0.5x`）。<br>Swimming speed (`0.5x` is the default). |
| **Mode** | OFF / CLOCK | `CLOCK` で時刻・日付・曜日を表示、`OFF` で魚と水草のみ表示します。<br>`CLOCK` displays time, date, and weekday; `OFF` shows the aquarium only. |
| **Camera** | FIXED / FOLLOW | `FIXED` は定点視点、`FOLLOW` は先頭の魚を緩やかに追従します。<br>`FIXED` keeps a steady framing; `FOLLOW` gently tracks the lead fish. |

## 動作環境 ／ System Requirements

- **OS**：Windows 10（1809以降）／ Windows 11（64-bit）
- **Microsoft Edge WebView2 Runtime**：通常版・Lite版ともに使用します（Windows 11 は標準搭載、Windows 10 も Microsoft Edge 導入環境であれば通常すでにインストールされています）。
  Required by both editions (built into Windows 11 and present on most Windows 10 PCs with Microsoft Edge).
- **Lite版のみ追加で必要**：`.NET 8 Windows Desktop Runtime` (x64)

## ライセンス ／ License

© juno-cloud. All rights reserved.

- **個人利用OK**：ご自身のPCでの個人的な利用は無料でご自由にお使いいただけます。
- **再配布・販売・改変は禁止**：本ソフトウェアを他サイトや別サービスへ転載してダウンロード可能にすること（二次配布）、販売すること、商用目的で利用すること、および改変・解析（逆コンパイル等）することは禁止します。紹介される際は、ファイル直リンクではなくこのページのURLをご案内ください。

Free for personal, non-commercial use on your own devices.  
Redistribution (hosting or mirroring on external sites), resale, commercial use, modification, or reverse engineering of this software is strictly prohibited. Please link to this page when sharing.
