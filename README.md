# 🐠 PolyAquarium screensaver

[![Downloads](https://img.shields.io/github/downloads/juno-cloud/PolyAquarium/total)](https://github.com/juno-cloud/PolyAquarium/releases) [![License](https://img.shields.io/badge/License-Personal%20Use%20Only-blue)](#license)

> 🇯🇵 **日本語版はこちら ↓ / Japanese version is below ↓** — [日本語へ / Skip to Japanese](#japanese)

A 3D wireframe fish screensaver for Windows 10 / 11, featuring five color themes and an optional digital clock.

![PolyAquarium](images/cover.jpg)

![Swimming demo](images/swimming.gif)

## 📑 Contents / 目次

- [✨ Features](#features)
- [📥 Download](#download)
- [💾 Installation](#installation)
- [🎨 Themes](#themes)
- [🔧 Settings](#settings)
- [💻 System Requirements](#system-requirements)
- [📜 License](#license)
- [🇯🇵 日本語版 / Japanese version](#japanese)
  - [✨ 特徴 ／ Features](#features-ja)
  - [📥 ダウンロード ／ Download](#download-ja)
  - [💾 インストール方法 ／ Installation](#installation-ja)
  - [🎨 テーマ一覧 ／ Themes](#themes-ja)
  - [🔧 設定項目 ／ Settings](#settings-ja)
  - [💻 動作環境 ／ System Requirements](#system-requirements-ja)
  - [📜 ライセンス ／ License](#license-ja)

<a id="features"></a>
## ✨ Features

- **Lightweight low-poly 3D rendering**: Procedural 3D mesh (494 vertices, 864 triangles) with real-time spine undulation and fin animation.
- **Five themes and random switching**: Five color themes tailored for comfortable viewing, plus a Random option that picks a theme on each launch.
- **Clock display (ON / OFF)**: Optional time, date, and weekday display at the top of the screen (can be turned off).

<a id="download"></a>
## 📥 Download

> ⚠️ **First download & run**
>
> If your browser says the file "isn't downloaded often" or similar, choose **Keep**.  
> When you run it, Windows SmartScreen may show "Windows protected your PC". This is a confirmation shown for independently developed software from an unregistered publisher — it does not mean the file is a virus. To use it, choose **More info** → **Run anyway**.

Two editions are available for Windows with identical features and visuals.  
Try the lightweight **Lite Edition** first. If Windows prompts you to install `.NET`, you can either follow the prompt to install it, or simply download the **Standard Edition** instead if you're unsure or prefer no extra setup.

- **[Download Lite](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.zip)** (about 0.8 MB) — Zip with readme included.
  - **Try this one first.** Runs immediately if `.NET 8 Windows Desktop Runtime` is already on your PC (prompts to install if missing).

- **[Download Standard](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.zip)** (about 64 MB) — Zip with readme included.
  - All-in-one single-file build with the `.NET 8` runtime bundled. Use this if you want everything self-contained with no runtime prompt.

<a id="installation"></a>
## 💾 Installation

1. Download `PolyAquarium-Lite.scr` (Lite) first, or `PolyAquarium.scr` (Standard) if you prefer everything bundled.
2. Right-click the `.scr` file and select **Install** (or copy it into `C:\Windows\System32`).
3. In the Screen Saver Settings window, adjust options via **Settings**, set your idle wait time, and click **OK**.

<a id="themes"></a>
## 🎨 Themes

### Deep Navy

![Deep Navy](images/theme-deep-navy.png)

Default theme with cool white wireframes over a dark navy gradient background.

### Cyber Mint

![Cyber Mint](images/theme-cyber-mint.png)

Mint-green wireframes on a near-black background.

### Neon

![Neon](images/theme-neon.png)

Pink-glowing wireframes and gradient faces over a multi-layered purple and teal background.

### E-Ink

![E-Ink](images/theme-e-ink.png)

Matte dark-ink lines on a soft paper-toned background with no glow.

### Game Boy

![Game Boy](images/theme-game-boy.png)

Reflective monochrome green LCD style with subtle line shadows and surface grain.

> Note: This screenshot shows Pomodoro mode; the screensaver does not include the Pomodoro feature.

<a id="settings"></a>
## 🔧 Settings

Click **Settings** in the Windows Screen Saver Settings window to configure the options below. Changes are saved automatically.

### DESIGN

| Option | Values | Description |
|---|---|---|
| **Theme** | Deep Navy / Cyber Mint / Neon / E-Ink / Game Boy / Random | Selects the color theme, or `Random` to pick one at random on each start. |
| **Type** | Goldfish | Fish species (currently goldfish only). |
| **Fish** | 1 / 2 / 3 / 5 | Number of fish in the tank. |
| **Fill** | ON / OFF | `ON` fills/occludes mesh faces; `OFF` renders see-through wireframe lines only. |
| **Plants** | ON / OFF | Shows or hides the wireframe aquatic plants. |

### SYSTEM

| Option | Values | Description |
|---|---|---|
| **Speed** | 0.5x / 1.0x / 1.5x | Swimming speed (`0.5x` is the default). |
| **Mode** | OFF / CLOCK | `CLOCK` displays time, date, and weekday; `OFF` shows the aquarium only. |
| **Camera** | FIXED / FOLLOW | `FIXED` keeps a steady framing; `FOLLOW` gently tracks the lead fish. |

<a id="system-requirements"></a>
## 💻 System Requirements

- **OS**: Windows 10 (1809 or later) / Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime**: Required by both editions (built into Windows 11 and present on most Windows 10 PCs with Microsoft Edge).
- **Lite Edition only**: `.NET 8 Windows Desktop Runtime` (x64)

<a id="license"></a>
## 📜 License

© juno-cloud. All rights reserved.

Free for personal, non-commercial use on your own devices.  
Redistribution (hosting or mirroring on external sites), resale, commercial use, modification, or reverse engineering of this software is strictly prohibited. Please link to this page when sharing.

---

<a id="japanese"></a>
# 🇯🇵 日本語版

ワイヤーフレームの魚が泳ぐ、Windows 10 / 11 用の3Dスクリーンセーバーです。5種類のカラーテーマと時計表示に対応しています。

![泳ぐ様子／Swimming demo](images/swimming.gif)

## 📑 目次

- [✨ 特徴 ／ Features](#features-ja)
- [📥 ダウンロード ／ Download](#download-ja)
- [💾 インストール方法 ／ Installation](#installation-ja)
- [🎨 テーマ一覧 ／ Themes](#themes-ja)
- [🔧 設定項目 ／ Settings](#settings-ja)
- [💻 動作環境 ／ System Requirements](#system-requirements-ja)
- [📜 ライセンス ／ License](#license-ja)

<a id="features-ja"></a>
## ✨ 特徴 ／ Features

- **軽量なローポリ3D描画**：494頂点・864三角形の手続き生成メッシュで、背骨のしなりやヒレの揺れをリアルタイムに描画します。
- **5種類のテーマ＋ランダム切替**：好みに合わせてテーマを選択でき、起動ごとのランダム表示にも対応しています。
- **時計表示（ON / OFF）**：画面上部に時刻・日付・曜日を表示できます（魚のみ表示するOFFモードへ切替可能）。

<a id="download-ja"></a>
## 📥 ダウンロード ／ Download

> ⚠️ **はじめてダウンロード・実行するときの注意**
>
> ダウンロード時にブラウザが「通常はダウンロードされません」と表示した場合は、「保存」を選んでください。  
> 実行時に SmartScreen が「Windows によって PC が保護されました」と表示することがあります。これは発行元が未登録の個人制作ソフトであるための確認で、ウイルスという意味ではありません。使う場合は「詳細情報」→「実行」を選んでください。

Windows用スクリーンセーバー（`.scr`）は **Lite版** と **通常版** の2種類があります（機能や見た目はどちらも同じです）。  
まずは容量の小さい **Lite版** から試してみてください。起動時に「`.NET` をインストールしますか？」といった案内が出た場合は、そのまま案内どおりインストールして使うこともできますし、よくわからない場合や追加インストールをしたくない場合は **通常版** をダウンロードしてください。

- **[Lite版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.zip)**（約 0.8 MB）— readme同梱のzip版です。
  - **まずはこれからお試しください。** PCに `.NET 8` 実行環境が入っていればそのまま動作します（未導入の場合はインストール案内が表示されます）。

- **[通常版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.zip)**（約 64 MB）— readme同梱のzip版です。
  - 実行環境（`.NET 8`）が最初から全部入った単一ファイル版です。Lite版で案内が出てよくわからない場合や、これ1つだけで動かしたい場合はこちらを使ってください。

<a id="installation-ja"></a>
## 💾 インストール方法 ／ Installation

1. 上の「ダウンロード」から、まずは `PolyAquarium-Lite.scr`（Lite版）を保存します（うまく動かない・よくわからない場合は `PolyAquarium.scr`（通常版）を保存してください）。
2. ダウンロードした `.scr` ファイルを右クリックし、**「インストール」** を選択します（メニューに表示されない場合は `C:\Windows\System32` フォルダへコピーしてください）。
3. 開いた「スクリーンセーバーの設定」画面で **「設定」** から好みを選び、待ち時間を指定して **「OK」** を押すと完了です（「プレビュー」ボタンでフルスクリーン動作確認ができます）。

<a id="themes-ja"></a>
## 🎨 テーマ一覧 ／ Themes

### Deep Navy（濃紺）

![Deep Navy](images/theme-deep-navy.png)

深海をイメージした濃紺グラデーション背景に、白系のワイヤーフレームを表示する標準テーマです。

### Cyber Mint（サイバーミント）

![Cyber Mint](images/theme-cyber-mint.png)

黒に近い暗色の背景に、ミントグリーンのワイヤーフレームを表示します。

### Neon（ネオン）

![Neon](images/theme-neon.png)

紫〜青緑の多層グラデーション背景に、ピンク系の発光ワイヤーとグラデーション面を表示します。

### E-Ink（Eインク）

![E-Ink](images/theme-e-ink.png)

落ち着いた紙色の背景にダークグレーの線を描画する、発光なしのマットなテーマです。

### Game Boy（ゲームボーイ）

![Game Boy](images/theme-game-boy.png)

反射型モノクロ液晶の色味・残像風の影・表面の粒子感（グレイン）を再現したテーマです。

> ※画像はポモドーロモードの表示です。スクリーンセーバーにはポモドーロ機能はついていません。  

<a id="settings-ja"></a>
## 🔧 設定項目 ／ Settings

Windowsの「スクリーンセーバーの設定」画面で **「設定（Settings）」** ボタンを押すと設定ダイアログが開きます。変更内容は保存され、次回起動時から反映されます。

### DESIGN

| 項目 | 選択肢 | 内容 |
|---|---|---|
| **Theme** | Deep Navy / Cyber Mint / Neon / E-Ink / Game Boy / Random | カラーテーマの選択。`Random` を選ぶと起動ごとに5種からランダムで表示します。 |
| **Type** | Goldfish | 魚の種類（現在は「金魚」のみ。今後追加予定）。 |
| **Fish** | 1 / 2 / 3 / 5 | 泳ぐ魚の数。 |
| **Fill** | ON / OFF | 三角形メッシュの面塗りの切り替え。`OFF` にすると反対側のワイヤーまで透けて見えます。 |
| **Plants** | ON / OFF | 水草の表示切り替え。 |

### SYSTEM

| 項目 | 選択肢 | 内容 |
|---|---|---|
| **Speed** | 0.5x / 1.0x / 1.5x | 魚の泳ぐ速度（標準は `0.5x`）。 |
| **Mode** | OFF / CLOCK | `CLOCK` で時刻・日付・曜日を表示、`OFF` で魚と水草のみ表示します。 |
| **Camera** | FIXED / FOLLOW | `FIXED` は定点視点、`FOLLOW` は先頭の魚を緩やかに追従します。 |

<a id="system-requirements-ja"></a>
## 💻 動作環境 ／ System Requirements

- **OS**：Windows 10（1809以降）／ Windows 11（64-bit）
- **Microsoft Edge WebView2 Runtime**：通常版・Lite版ともに使用します（Windows 11 は標準搭載、Windows 10 も Microsoft Edge 導入環境であれば通常すでにインストールされています）。
- **Lite版のみ追加で必要**：`.NET 8 Windows Desktop Runtime` (x64)

<a id="license-ja"></a>
## 📜 ライセンス ／ License

© juno-cloud. All rights reserved.

- **個人利用OK**：ご自身のPCでの個人的な利用は無料でご自由にお使いいただけます。
- **再配布・販売・改変は禁止**：本ソフトウェアを他サイトや別サービスへ転載してダウンロード可能にすること（二次配布）、販売すること、商用目的で利用すること、および改変・解析（逆コンパイル等）することは禁止します。紹介される際は、ファイル直リンクではなくこのページのURLをご案内ください。
