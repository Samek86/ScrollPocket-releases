<p align="center">
  <img alt="ScrollPocket" src="docs/app-icon.png" width="96">
</p>

<h1 align="center">ScrollPocket</h1>

<p align="center">画面の上端から引き出す、ポケット型の常駐アプリ。<br>お気に入り、メモ、Todo を、作業中の画面からすぐ開く。</p>

<p align="center">
  <a href="https://github.com/Samek86/ScrollPocket-releases/releases/latest"><img alt="Windows 用をダウンロード" src="https://img.shields.io/badge/%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-Windows-7160e8?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/%E5%AF%BE%E5%BF%9C-Windows-0078D4?logo=windows&logoColor=white">
  <img alt=".NET Framework 4.8" src="https://img.shields.io/badge/.NET_Framework-4.8-512BD4?logo=dotnet&logoColor=white">
  <a href="https://github.com/Samek86/ScrollPocket-releases/releases/latest"><img alt="最新版" src="https://img.shields.io/github/v/release/Samek86/ScrollPocket-releases?label=%E6%9C%80%E6%96%B0%E7%89%88&color=7160e8"></a>
</p>

<br>

<p align="center">
  <img alt="ポケットを開いた画面" src="docs/pocket.png" width="760">
</p>

## まずはこれだけ

1. マウスを画面のいちばん上へ移し、ホイールを手前（下）に回す。ポケットが上から下りてくる。
2. 中のパック（お気に入り、メモ、Todo など）を使う。
3. 使い終わったら、同じ場所でホイールを奥（上）に回すか、ポケット下の ▲ を押してしまう。

キーボードなら `Ctrl`+`Alt`+`S` でも開閉できる。詳しい使い方は、ScrollPocket の画面で `F1`、またはタスクトレイの「使い方」から開ける。

## 画面の名前

| 名前 | 何か |
| --- | --- |
| ポケット | 画面の上端から下りてくる領域。下の境目をドラッグすると高さを変えられる |
| パック | ポケットに入れる機能。最大 4 個まで並べられる |
| 右の操作列 | パックの追加、別ウィンドウでの表示、設定 |
| 閉じる（▲） | ポケットをしまう |

別ウィンドウに出したパックは、ポケットを閉じても残せる。同じパックを、ポケットと別ウィンドウの両方に同時には出せない。

## 使えるパック

| パック | できること |
| --- | --- |
| お気に入り | よく使うフォルダ、ファイル、URL、リモートデスクトップをまとめて開く |
| メモ | Markdown で書き、フォルダで整理する |
| Todoリスト | グループごとに管理し、期限に通知する |
| カレンダー | 祝日入りの月表示に予定を登録し、時間になったら通知する |
| 付箋ノート | デスクトップに貼る付箋を作り、まとめて管理する |
| 定型文 | メールや伝言の文面を保存し、日付入りでコピーする |
| キャプチャ | 画面の一部を切り取り、画面に貼り付けて見比べる |
| ファイルポケット | ファイルを一時的に置き、あとで開く・コピーする |
| タイマー | カウントダウン、時刻アラーム、ポモドーロ |
| アナログ時計 | デザインを選べる時計。デスクトップに置くこともできる |
| 天気 | 地域ごとの時間別予報と数日分の予報 |
| 電車情報 | JR西日本、阪急電鉄の運行情報 |

ファイルサーバー上のフォルダを指定すると、お気に入り、メモ、Todo、カレンダーをチームで共有できる。

## 開き方

ふだんは、画面の上端でホイールを回すのがいちばん速い。

| 操作 | 働き |
| --- | --- |
| 画面の上端でホイールを下へ / 上へ | 開く / 閉じる |
| 画面左上の角にマウスを入れる | ▼ が出る。押すと開く |
| タスクトレイのアイコンをダブルクリック | 開く / 閉じる |
| `Ctrl`+`Alt`+`S` | 開く / 閉じる |
| ドラッグしたまま画面の上端に止める | 開く（設定でオンのとき） |

ディスプレイが複数あるときは、マウスがある画面にポケットが開く。別の画面の上端でホイールを下に回すと、ポケットはその画面へ移る。

## ダウンロード

[最新のリリース](https://github.com/Samek86/ScrollPocket-releases/releases/latest) から `ScrollPocket.exe` を取り、好きなフォルダに置いて実行する。インストーラはない。

同じリリースにある `ScrollPocket.exe.sha256` は、ファイルが途中で変わっていないかを照合するためのものである。

起動時に、このリポジトリの新しい版を確認して更新できる。設定画面の「起動」で止められる。

### 動作環境

- Windows 10 以降
- .NET Framework 4.8
- メモのプレビューなど、一部の表示には Microsoft Edge WebView2 ランタイム

設定とデータは `%APPDATA%\ScrollPocket` に保存される。

## ショートカット

はじめから有効なもの。設定画面の「ショートカット」で変更できる。

| キー | 働き |
| --- | --- |
| `Ctrl`+`Alt`+`S` | ポケットを開く・閉じる |
| `F1` | 使い方を開く |
| `Alt`+`N` | 新しい付箋を開く |
| `Alt`+`H` | 選んでいる付箋を隠す |
| `Alt`+`S` | 隠している付箋をすべて表示する |
| `Ctrl`+`Alt`+`C` | 範囲を選んでキャプチャする |

## このリポジトリ

配布専用である。ソースコードは置いていない。公開するファイルは `ScrollPocket.exe` と `ScrollPocket.exe.sha256` だけである。
