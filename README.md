# 時間計算機（PWA対応版）

2つの時刻の差をリアルタイムに計算できるシンプルなWebアプリです。
GitHub Pages に公開すれば、Androidタブレット・スマホのホーム画面にアプリとして追加でき、オフラインでも動作します。

## ファイル構成

```text
time-calculator/
├── index.html
├── manifest.webmanifest
├── sw.js
└── icons/
    ├── icon.svg
    ├── icon-192.png
    ├── icon-512.png
    └── icon-maskable-512.png
```

## GitHub Pages で公開する手順

1. GitHub で新しいリポジトリを作成します（例：`time-calculator` / Public）。
2. リポジトリ画面の **Add file → Upload files** から、`time-calculator` フォルダの中身（`index.html`, `manifest.webmanifest`, `sw.js`, `icons/` フォルダ）をすべてアップロードしてコミットします。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment → Source** を **Deploy from a branch** にし、Branch を `main`（フォルダは `/ (root)`）にして **Save** を押します。
5. 1〜2分ほど待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

## Androidタブレットのホーム画面に追加する手順

1. タブレットの Chrome で公開された URL を開きます。
2. 右上のメニュー（`⋮`）→ **「アプリをインストール」** または **「ホーム画面に追加」** をタップします。
3. ホーム画面にアイコンが追加され、以降は普通のアプリのように全画面＆オフラインで使えます。
