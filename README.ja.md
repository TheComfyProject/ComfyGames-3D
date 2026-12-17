<div align="center">

# ComfyGames-3D

[English](README.md) · **日本語**

**3Dゲーム2本、それぞれ1つのHTMLファイル。**

アーケードレースのTurbo Kart 8と、ボクセルサンドボックスの
ComfyCraftをまとめたパックです。アカウント不要、インストール不要。
どちらも単一ファイルで完全オフラインで動きます。

[![Version](https://img.shields.io/badge/version-v1.0-blue)](https://github.com/TheComfyProject/ComfyGames-3D/releases/tag/v1.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyGames-3D/)

### [オンラインで試す](https://thecomfyproject.github.io/ComfyGames-3D/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/TheComfyProject/ComfyGames-3D/releases/latest)

</div>

## ゲーム一覧

### Turbo Kart 8: Overdrive Deluxe

![Turbo Kart 8](docs/screenshots/turbokart.png)

3Dアーケードカートレーサーです。8台のカートで3つのサーキット
（Sunshine Circuit、Starlight Rainbow Road、Magma Fortress）を走り、
ドリフトでミニターボを溜め、アイテムを投げ、ガレージでドライバーや
パーツをアンロックできます。モードはGrand Prix、VS Race、Battle Mode、
ゴーストアタック付きTime Trials、そしてP2Pオンラインロビーです。

### ComfyCraft

![ComfyCraft](docs/screenshots/comfycraft.png)

ブラウザで遊べるボクセルサンドボックスです。シードからワールドを生成し、
ブロックを掘り、道具や防具をクラフトし、空腹を満たしながら、
好きなものを建てられます。サバイバルとクリエイティブの2モード
（クリエイティブではSpaceをダブルタップで飛行）。ワールドは
あなたのデバイスのブラウザのIndexedDBに保存されます。

## v1.0の更新内容

ComfyGames-3Dパックの初回リリースです。Turbo Kart 8: Overdrive
DeluxeとComfyCraftを、ランチャーページ付きで1つのリポジトリに
まとめました。どちらも自己完結した単一HTMLファイルで、
読み込み時の外部リクエストはありません。ネットワークを使うのは
任意のTurbo Kart 8オンラインロビーだけです。

## 始め方

### 方法1: オンラインで遊ぶ

[ライブデモ](https://thecomfyproject.github.io/ComfyGames-3D/)を開いて、
ゲームを選んでください。

### 方法2: ダウンロードしてローカルで遊ぶ

[最新リリース](https://github.com/TheComfyProject/ComfyGames-3D/releases/latest)から
`TurboKart8.html` や `ComfyCraft.html` をダウンロードし、モダンブラウザで
開いてください。各ゲームに必要なものはすべてファイル内に埋め込まれていて
（Three.js、CSS、使用するフォント）、CDNへのリクエストもビルドも不要です。
ソロプレイはローカルファイルからでも完全オフラインで動きます。
ネットワーク接続が必要なのはTurbo Kart 8のオンラインロビーだけです。

## 操作方法

### Turbo Kart 8

| 操作 | キー |
| --- | --- |
| 加速 / ブレーキ | W / S または ↑ / ↓ |
| 左右にステア | A / D または ← / → |
| ホップ、トリック、ドリフト | Space または Shift |
| アイテム使用 / シールド保持 | E / Enter / Z / 左クリック |
| 前 / 後ろに投げる | W + E / S + E |
| 後ろを見る / レスキュー | C / R |

タッチデバイスではタッチ操作が使えます。

### ComfyCraft

| 操作 | キー |
| --- | --- |
| 移動 | W A S D |
| 視点 | マウス（画面クリックでポインタロック） |
| ブロックを掘る | 左クリック長押し |
| ブロック設置 / 食べる / 作業台を使う | 右クリック |
| ジャンプ | Space |
| ダッシュ | Shift または W ダブルタップ |
| 飛行（クリエイティブ） | Spaceダブルタップ、Space / Shiftで上昇 / 下降 |
| インベントリとクラフト | E |
| ホットバー選択 | 1-9 またはマウスホイール |
| 一時停止 | Esc |

タッチデバイスではタッチ操作（D-pad、MINE、USE、JUMP）が表示されます。

## オンライン対戦の仕組み

オンライン対戦はPeerJS / WebRTCのP2Pロビーです。1人が部屋を作って
Room IDを共有し、友達がそのIDで参加します。ゲームサーバーはなく、
接続は公開のPeerJSシグナリングサービス経由で確立されるため、
オンライン対戦にはネットワーク接続が必要です。このパックの
それ以外の部分はすべてオフラインで動きます。

## プライバシー

アカウントなし、解析なし、トラッキングなし。ComfyCraftのワールドと
Turbo Kart 8の進行状況はブラウザ内にローカル保存されます。
ネットワーク通信は上記のTurbo Kart 8オンラインロビー（任意）だけです。
直接のP2P接続ではどれも同じですが、IPアドレスは部屋の他のプレイヤーに
見えるので、Room IDは信頼できる人にだけ共有してください。

## 既知の制限

- Turbo Kart 8のタイトル画面にはまだv1.0-betaと表示されます
- 実機2台でのオンライン対戦はまだ検証できていません
- セーブデータはブラウザ内に保存されます。サイトデータを消すとComfyCraftのワールドとTurbo Kart 8の進行状況も消えます

## ライセンス

MIT。[LICENSE](LICENSE)を参照してください。埋め込みライブラリは
それぞれのライセンスを保持します。Three.jsとPeerJSはMITライセンスです。
