# Suck Fplitwise

Premiumプランは意地でも払いません。

旅行の立て替えを記録して、誰が誰にいくら払えば精算が終わるかを最少の送金回数で出す割り勘アプリです。
**参加リンクを開くだけで、アカウントなしで誰でも使えます。**

- データの保存先: Firebase Cloud Firestore（無料枠で十分）
- 公開先: GitHub Pages（無料）
- 電波が弱い場所でも使えます（オフライン中の記録は、つながったときに自動で同期されます）
- 日本語と英語を切り替えられます（右上のボタン。初回は端末の言語に合わせて自動で選ばれます）

## ファイル

| ファイル | 中身 |
|---|---|
| `index.html` | アプリ本体 |
| `firebase-config.js` | Firebaseの接続設定（手順3で書き換える） |
| `firestore.rules` | データベースのアクセスルール（手順4で貼り付ける） |
| `manifest.webmanifest`・`sw.js`・`icon-*.png` | ホーム画面に追加したときのアプリ設定・アイコン・オフライン用キャッシュ |
| `og.png` | LINEなどでリンクを送ったときに出るプレビュー画像 |

`firebase-config.js` が `null` のままだと、その端末だけに保存されるお試しモードで動きます。

## セットアップ手順

### 1. Firebaseプロジェクトを作る
1. https://console.firebase.google.com をGoogleアカウントで開く
2. 「プロジェクトを作成」→ 名前は `suck-fplitwise` など何でもOK
3. Googleアナリティクスはオフでよい

### 2. Firestoreを有効にする
1. 左メニュー「構築」→「Firestore Database」→「データベースを作成」
2. ロケーションは `asia-northeast1（東京）`
3. 「本番環境モード」を選んで作成

### 3. Webアプリを登録して設定をコピーする
1. プロジェクトの概要の横の歯車 →「プロジェクトの設定」
2. 「マイアプリ」で `</>`（ウェブ）を押し、名前を付けて登録（Hostingのチェックは不要）
3. 表示される `firebaseConfig = { ... }` の中身を、`firebase-config.js` の `null` と置き換える

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "suck-fplitwise.firebaseapp.com",
  projectId: "suck-fplitwise",
  storageBucket: "suck-fplitwise.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

この値はパスワードではなく、ブラウザに公開される前提のものです。データの守りは手順4のルールで行います。

### 4. アクセスルールを設定する
1. Firestore Database →「ルール」タブ
2. `firestore.rules` の中身を全部貼り付けて「公開」

このルールでできること：
- 参加リンク（旅行ID）を知っている人だけが、その旅行を読み書きできる
- 旅行の一覧を取得することはできないので、他人の旅行を探し出せない
- 旅行は完全には削除できず「ゴミ箱」に移るだけ（30日間はアプリから元に戻せる）

`firestore.rules` を変更したときは、この手順でもう一度貼り付けて「公開」してください。

### 5. GitHub Pagesで公開する
1. GitHubで新しいリポジトリを作り、この3ファイル（＋README）を入れる
2. リポジトリの Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にして保存
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けるようになる

### 6. 使う
1. 公開URLを開いて旅行を作る
2. 旅行の画面の「参加リンクをコピー」を押してLINEで送る
3. 友達はリンクを開いて自分の名前を選ぶだけで参加できる

## ホーム画面に追加
- iPhone: Safariで開いて、共有ボタン →「ホーム画面に追加」
- Android: アプリの「追加する」ボタン、またはChromeのメニュー →「ホーム画面に追加」

## 注意
- 参加リンクを知っている人は誰でも、その旅行の記録や支出の削除ができます。リンクは旅行メンバーにだけ送ってください。
- 旅行を消すとゴミ箱に移ります。旅行一覧の下の「ゴミ箱」から30日間は元に戻せます。
- 旅行一覧には「その端末で開いたことがある旅行」だけが並びます。別の端末では、参加リンクをもう一度開いてください。
