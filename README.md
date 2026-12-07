# 🐠 PolyAquarium screensaver

[![Downloads](https://img.shields.io/github/downloads/juno-cloud/PolyAquarium/total)](https://github.com/juno-cloud/PolyAquarium/releases) [![License](https://img.shields.io/badge/License-Personal%20Use%20Only-blue)](#license) [![Sponsor](https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F%20Sponsor-ff69b4?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/juno-cloud)

> リアルな魚が苦手な人でも楽しめる、ミニマルで落ち着くローポリアクアリウム  
> A minimalist, calming low-poly aquarium, enjoyable even for people who find realistic fish unsettling.

> 🇯🇵 **日本語版はこちら ↓ / Japanese version is below ↓** — [日本語へ / Skip to Japanese](#japanese)

A 3D wireframe fish screensaver for Windows 10 / 11, featuring five color themes and an optional digital clock.

![PolyAquarium](images/cover.jpg)

![Swimming demo](images/swimming.gif)

## 📑 Contents

- [✨ Features](#features)
- [📥 Download](#download)
- [💾 Installation](#installation)
- [🎨 Themes](#themes)
- [🔧 Settings](#settings)
- [💻 System Requirements](#system-requirements)
- [📜 License](#license)
- [❤️ Support](#support)
- [🇯🇵 日本語版 / Japanese version](#japanese)

<a id="features"></a>
## ✨ Features

The defining feature is the contrast between the stylish low-polygon geometry and the smooth, lifelike way the fish swim. Geometric, art-like fish glide gracefully and comfortably around your screen.

- Design-obsessed minimalism: a calm layout that never gets in the way of your work and blends into your space like part of your desk's interior.
- Five color/design themes: switch between five themes to match your mood or your room.
- An endlessly watchable, relaxing experience: smooth animation that helps you unwind during a break or a spare moment, just by glancing at the screen.

- **Lightweight low-poly 3D rendering**: Procedural 3D mesh (494 vertices, 864 triangles) with real-time spine undulation and fin animation.
- **Five themes and random switching**: Five color themes tailored for comfortable viewing, plus a Random option that picks a theme on each launch.
- **Clock display (ON / OFF)**: Optional time, date, and weekday display at the top of the screen (can be turned off).

<a id="download"></a>
## 📥 Download

> ⚠️ **First download & run**
>
> If your browser says the file "isn't downloaded often" or similar, choose **Keep**.  
> When you run it, Windows SmartScreen may show "Windows protected your PC". This is a confirmation shown for independently developed software from an unregistered publisher — it does not mean the file is a virus. To use it, choose **More info** → **Run anyway**.

**Not sure which to choose? Choose Standard (about 64 MB): it works out of the box, with no extra install. Want a smaller download? Choose Lite (about 0.8 MB, requires .NET 8).**

- **[Download Lite](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.zip)** (about 0.8 MB) — Zip with readme included. Runs immediately if `.NET 8 Windows Desktop Runtime` is already installed (prompts to install if missing).
- **[Download Standard](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.zip)** (about 64 MB) — Zip with readme included. All-in-one build with the `.NET 8` runtime bundled, no runtime prompt.

> 💡 **How to install**: After downloading, **unzip (extract) the `.zip` file**, then **right-click the `.scr` file inside and select "Install"** (on Windows 11, click **Show more options** → **Install** if needed).

<a id="installation"></a>
## 💾 Installation

1. Unzip the downloaded `.zip` file and take out the `.scr` file inside.
2. Use `PolyAquarium-Lite.scr` (Lite) first, or `PolyAquarium.scr` (Standard) if you prefer everything bundled.
3. Right-click the `.scr` file and select **Install**. On Windows 11, if **Install** does not appear in the menu, open **Show more options** first, or copy the `.scr` file into `C:\Windows\System32` (or `C:\Windows`).
4. In the Screen Saver Settings window, adjust options via **Settings**, set your idle wait time, and click **OK**.

> ⚠️ During installation or on first run, Windows SmartScreen or your antivirus software may show a warning. This is a standard check for independently developed software, not a virus. See the note in the **Download** section above.

<a id="themes"></a>
## 🎨 Themes

### Deep Navy
![Deep Navy](images/theme-deep-navy.png)
Cool white wireframes on a dark navy gradient — the default theme.

### Cyber Mint
![Cyber Mint](images/theme-cyber-mint.png)
Mint-green wireframes on a near-black background.

### Neon
![Neon](images/theme-neon.png)
Pink-glowing wireframes and gradient faces on a purple and teal background.

### E-Ink
![E-Ink](images/theme-e-ink.png)
Matte dark-ink lines on a soft paper-toned background, no glow.

### Game Boy
![Game Boy](images/theme-game-boy.png)
Monochrome green LCD style with subtle line shadows and surface grain.

> Note: This Game Boy screenshot shows Pomodoro mode; the screensaver does not include the Pomodoro feature.

<a id="settings"></a>
## 🔧 Settings

Click **Settings** in the Screen Saver Settings window. Changes are saved automatically.

### DESIGN

| Setting | Options | Description |
|---|---|---|
| **Theme** | Deep Navy / Cyber Mint / Neon / E-Ink / Game Boy | Color theme; **Random** picks one each start. |
| **Type** | Goldfish | Fish species (goldfish only). |
| **Fish** | 1 / 2 / 3 / 5 | Number of fish. |
| **Fill** | ON / OFF | `ON` fills mesh faces; `OFF` shows wireframe only. |
| **Plants** | ON / OFF | Show/hide aquatic plants. |

### SYSTEM

| Setting | Options | Description |
|---|---|---|
| **Speed** | 0.5x / 1.0x / 1.5x | Swimming speed (default 0.5x). |
| **Mode** | OFF / CLOCK | `CLOCK` shows time/date/weekday; `OFF` shows the aquarium only. |
| **Camera** | FIXED / FOLLOW | `FIXED` is a steady view; `FOLLOW` tracks the lead fish. |

<a id="system-requirements"></a>
## 💻 System Requirements

- **OS**: Windows 10 (1809 or later) / Windows 11 (64-bit)
- **Microsoft Edge WebView2 Runtime**: Required by both editions (built into Windows 11; on Windows 10, usually present with Microsoft Edge).
- **Lite Edition only**: `.NET 8 Windows Desktop Runtime` (x64)

<a id="license"></a>
## 📜 License

© juno-cloud. All rights reserved.

- **Free for personal, non-commercial use**: You may freely use this software on your own PC for personal, non-commercial purposes.
- **Redistribution, sale, and modification are prohibited**: You may not redistribute, sell, modify, or upload this software to other sites or services. Please link to this page when sharing.

<a id="support"></a>
## ❤️ Support

If you enjoy PolyAquarium, you can support its development via [GitHub Sponsors](https://github.com/sponsors/juno-cloud). Thank you!

---

<a id="japanese"></a>
# 🇯🇵 日本語版 / Japanese version

ワイヤーフレームの魚が泳ぐ、Windows 10 / 11 用の3Dスクリーンセーバー。5色のカラーテーマと、デジタル時計の表示切替（ON / OFF）ができます。

## 📑 目次

- [✨ 特長](#features-ja)
- [📥 ダウンロード](#download-ja)
- [💾 インストール](#installation-ja)
- [🎨 テーマ](#themes-ja)
- [🔧 設定](#settings-ja)
- [💻 動作環境](#system-requirements-ja)
- [📜 ライセンス](#license-ja)
- [❤️ 応援 ／ Support](#support-ja)

<a id="features-ja"></a>
## ✨ 特長 / Features

最大の特徴は、スタイリッシュなローポリゴン（低ポリゴン）の造形と、本物の魚のように滑らかでリアルな泳ぎの挙動のギャップです。幾何学的でアート作品のような魚たちが、画面の中を心地よく優雅に回遊します。

- デザインへの徹底したこだわり：作業の邪魔にならず、デスクのインテリアのように空間に馴染むミニマルな画面構成。
- 5種類のカラー・デザインテーマ：気分や部屋の雰囲気に合わせて切り替えられる5つのテーマを収録。
- いつまでも見ていられる癒やし体験：休憩時間やふとした瞬間に画面を眺めるだけでリラックスできる、滑らかなアニメーション。

- **軽量なローポリ3D描画**：手続き生成による3Dメッシュ（494頂点・864面）で、背骨のうねりやヒレの動きをリアルタイムにアニメーションします。
- **5種類のテーマ＋ランダム切替**：見ていて心地よい色合いに調整した5つのカラーテーマに加え、起動ごとにテーマをランダムで選ぶ「ランダム」も用意しています。
- **時計表示（ON / OFF）**：画面上部に時刻・日付・曜日を表示できます（非表示にもできます）。

<a id="download-ja"></a>
## 📥 ダウンロード / Download

> ⚠️ **はじめてダウンロード・実行するときの注意**
>
> ブラウザに「一般的にダウンロードされていません」などと表示された場合は、**「保存」** を選んでください。  
> 実行時に Windows SmartScreen が「Windows によって PC が保護されました」と表示される場合があります。これは、個人開発のソフトウェアが未登録の発行元であることへの確認表示で、ウイルスを意味するものではありません。利用するには **「詳細情報」→「実行」** を選んでください。

**迷ったら通常版（約64MB）：追加インストールなしでそのまま動く。容量を小さくしたいなら Lite版（約0.8MB、.NET 8 が必要）。**

- **[Lite版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium-Lite.zip)**（約 0.8 MB）— readme同梱のzip版です。PCに `.NET 8 Windows Desktop Runtime` が入っていればそのまま動作します（未導入の場合はインストール案内が表示されます）。
- **[通常版をダウンロード](https://github.com/juno-cloud/PolyAquarium/releases/download/v1.0.0/PolyAquarium.zip)**（約 64 MB）— readme同梱のzip版です。実行環境（`.NET 8`）が最初から全部入った単一ファイル版で、追加の案内は出ません。

> 💡 **インストール方法**：ダウンロードしたら **`.zip` ファイルを解凍（右クリック →「すべて展開」）し、出てきた `.scr` ファイルを右クリックして「インストール」** を選んでください（Windows 11 でメニューに出ない場合は「その他のオプションを確認」→「インストール」）。

<a id="installation-ja"></a>
## 💾 インストール / Installation

1. ダウンロードした `.zip` ファイルを解凍し、中の `.scr` ファイルを取り出します。
2. まずは `PolyAquarium-Lite.scr`（Lite版）を使います。うまく動かない・よくわからない場合は `PolyAquarium.scr`（通常版）を使ってください。
3. `.scr` ファイルを右クリックし、**「インストール」** を選択します。Windows 11 で「インストール」がメニューに表示されない場合は、**「その他のオプションを確認」** を開くか、`.scr` ファイルを `C:\Windows\System32`（または `C:\Windows`）へコピーしてください。
4. 開いた「スクリーンセーバーの設定」画面で **「設定」** から好みを選び、待ち時間を指定して **「OK」** を押すと完了です（「プレビュー」ボタンでフルスクリーン動作確認ができます）。

> ⚠️ インストール時や初回実行時に、Windows SmartScreen やウイルス対策ソフトの警告が出る場合があります。個人開発ソフトへの確認表示で、ウイルスではありません。詳しくは上の **ダウンロード** 節の注意を見てください。

<a id="themes-ja"></a>
## 🎨 テーマ / Themes

### Deep Navy（濃紺）
![Deep Navy](images/theme-deep-navy.png)
濃紺グラデーション背景に白系ワイヤーフレームを表示する標準テーマです。

### Cyber Mint（サイバーミント）
![Cyber Mint](images/theme-cyber-mint.png)
黒に近い暗色の背景に、ミントグリーンのワイヤーフレームを表示します。

### Neon（ネオン）
![Neon](images/theme-neon.png)
紫〜青緑のグラデーション背景に、ピンク系の発光ワイヤーとグラデーション面を表示します。

### E-Ink（イーインク）
![E-Ink](images/theme-e-ink.png)
紙色の背景にダークグレーの線を描画する、発光なしのマットなテーマです。

### Game Boy（ゲームボーイ）
![Game Boy](images/theme-game-boy.png)
モノクロ液晶の色味・残像風の影・表面の粒子感（グレイン）を再現したテーマです。

> このスクリーンショット（Game Boy テーマ）はポモドーロモード表示時のものです。スクリーンセーバー版にポモドーロ機能はありません。

<a id="settings-ja"></a>
## 🔧 設定 / Settings

「スクリーンセーバーの設定」画面で **「設定」** をクリックすると設定画面が開きます。変更は自動で保存されます。

### DESIGN（デザイン）

| 項目 | 選択肢 | 内容 |
|---|---|---|
| **Theme** | Deep Navy / Cyber Mint / Neon / E-Ink / Game Boy | カラーテーマ。**Random** は起動ごとにランダムで選択します。 |
| **Type** | Goldfish | 魚の種類（現在は「金魚」のみ）。 |
| **Fish** | 1 / 2 / 3 / 5 | 泳ぐ魚の数。 |
| **Fill** | ON / OFF | 三角形メッシュの面塗りの切り替え。 |
| **Plants** | ON / OFF | 水草の表示切り替え。 |

### SYSTEM（システム）

| 項目 | 選択肢 | 内容 |
|---|---|---|
| **Speed** | 0.5x / 1.0x / 1.5x | 魚の泳ぐ速度（既定は 0.5x）。 |
| **Mode** | OFF / CLOCK | `CLOCK` で時刻・日付・曜日を表示します。`OFF` は水槽のみ表示します。 |
| **Camera** | FIXED / FOLLOW | `FIXED` は定点視点、`FOLLOW` は先頭の魚を追いかけます。 |

<a id="system-requirements-ja"></a>
## 💻 動作環境 / System Requirements

- **OS**：Windows 10（1809以降）／ Windows 11（64-bit）
- **Microsoft Edge WebView2 Runtime**：通常版・Lite版ともに必要です（Windows 11 は標準搭載、Windows 10 は Microsoft Edge 導入環境であれば通常入っています）。
- **Lite版のみ追加で必要**：`.NET 8 Windows Desktop Runtime` (x64)

<a id="license-ja"></a>
## 📜 ライセンス / License

© juno-cloud. All rights reserved.

- **個人利用OK**：ご自身のPCでの個人的・非商用利用は無料でご利用いただけます。
- **再配布・販売・改変は禁止**：本ソフトウェアを他サイトやサービスへアップロード・販売・改変することを禁止します。共有する際はこのページへのリンクをお願いします。

<a id="support-ja"></a>
## ❤️ 応援 ／ Support

PolyAquarium を気に入っていただけたら、[GitHub Sponsors](https://github.com/sponsors/juno-cloud) から開発を応援していただけると嬉しいです。ありがとうございます！

