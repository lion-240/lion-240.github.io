# 文言の直し方（いちばん大事）

- **作品以外の文章** → `text.json`
- **作品の名前・説明文・リンク・サムネ** → `works.json`

直し方：GitHub でファイルを開く → 右上の鉛筆マーク（Edit）→ 書き換える → 緑の「Commit changes」。1〜2分で https://lion-240.github.io/ に反映されます。

- 改行したいところには `<br>` と書きます（例：`"昨日より、<br>ちょっと自分を好きになる。"`）。
- `"` と `,`（カンマ）は消さないように注意。文章の中で `"` を使いたいときは「」を使ってください。

| text.json の名前 | 場所 |
|---|---|
| hello | 左上の L を押すと出るあいさつ |
| pickupSub / pickupCatch / pickupText | me:mo の読み方・キャッチコピー・説明文 |
| step1Title / step1Small | STEP 1 の見出しと右の小さい文字 |
| slidesButton / slidesHint / slidesDone | 資料のボタン、スライド下の案内、最後まで見たときの文 |
| step2Title / step2Small | STEP 2 の見出しと右の小さい文字 |
| worksLead | Works の見出しの下の一言 |
| hobbyLabel / hobby, skillLabel / skill, scaryLabel / scary | プロフィールの見出しと中身 |
| contact | 連絡先 |
| closeMessage | 「×」を押すと出る一言 |
| logNote | LOG の注意書き |

works.json の `note`（説明文）・`name`・`sub` でも `<br>` で改行できます。

---

# lion240 ポートフォリオサイト　引き継ぎメモ

lion240 の作品をまとめたポートフォリオサイトです。
このメモは、あとから一緒に作業する人のために書いています。
むずかしいところは飛ばしてOK。**作品の追加・差し替えは `works.json` を書きかえるだけ**でできます。

---

## 1. ファイルの場所と役割

```
lion-240.github.io/
├─ index.html      … サイト本体（見た目・動き・me:mo の説明スライドが入っている）
├─ works.json      … 作品リスト（名前・説明・リンク・サムネ）← いちばんよく触るファイル
├─ README.md       … このメモ
└─ img/
   ├─ thumbs/      … 作品のサムネ（16:9）
   │    tokugi.jpg / pokepochi.jpg / susulog.jpg / angel.jpg
   │    gyoza.jpg / mahjong.jpg / mimi.jpg
   └─ memo/        … me:mo（代表作）のアイコンと画面写真
```

※ `works.json` はサイトから読みこんで表示しています。
パソコンで index.html をダブルクリックしただけだと作品リストが出ないことがあります（ブラウザの安全のしくみのため）。
GitHub Pages など、インターネット上に置けば正しく表示されます。

---

## 2. ページの並び

1. ローディング（パソコンの起動画面ふう）
2. タイトル「My portfolio」と「① えらぶ → ② 読む → ③ 開く」の案内
3. **me:mo（代表作）**
   - STEP 1：説明資料4枚をページの中でめくって読める（4枚見ると「♡読んでくれてありがとう」に変わる）
   - STEP 2：女性版・男性版を開くボタンとQRコード
4. **Works**（App ／ Game ／ Web の3つに分けて表示）
5. Profile（profile.txt ふうのウィンドウ）と Contact
6. 画面下の Dock（TOP / WORKS / PROFILE / TRASH）

---

## 3. 作品を足す・直すとき（works.json）

`works.json` は「sections（グループ）」の中に「items（作品）」が入っています。
グループは今 `app`（アプリ）・`game`（ゲーム）・`web`（サイト）の3つです。

作品1つ分はこんな形です。コピーして、同じグループの最後に足してください。

```json
{
  "en": "Susu Log",
  "name": "すすログ",
  "sub": "RAMEN LOG",
  "tag": "#APP",
  "note": "食べたラーメンを記録して、ちょっとずつ詳しくなれるアプリ。",
  "url": "https://lion-240.github.io/susulog/",
  "thumb": "img/thumbs/susulog.jpg",
  "button": "app"
}
```

| 項目 | 何を書く？ |
|---|---|
| `en` | カード上の英語見出し（No.○○ ／ ここ）。短めがきれい |
| `name` | 作品名（日本語） |
| `sub` | 作品名の下の小さい英字 |
| `tag` | ピンクの四角タグ（#APP / #GAME / #WEB など） |
| `note` | 説明文。1〜2行くらい |
| `url` | 押したときに飛ぶ先。まだなければ `""` |
| `thumb` | サムネ画像の場所。まだなければ `""`（仮の枠が出ます） |
| `button` | ボタンの文字：`app`＝アプリを開く／`game`＝ゲームであそぶ／`site`＝サイトを見る／`soon`＝ただいま制作中 |

**気をつけること**
- 項目と項目のあいだの `,`（カンマ）を忘れない。最後の作品のうしろにはカンマをつけない。
- 文字は `"` でかこむ。
- 番号（No.02〜）は上から順に自動でつきます。
- QRコードも `url` から自動で作られます。
- 書きかえたら、https://jsonlint.com などに貼って「Valid JSON」と出るか確認すると安心です。

---

## 4. サムネの作り方

- サイズ：**16:9（1920×1080px）**。Canva の「プレゼンテーション（16:9）」でOK
- 文字は端ぎりぎりに置かず、少し内側に
- 保存：JPG で `img/thumbs/` に入れ、`works.json` の `thumb` にファイル名を書く
- 重いと表示が遅くなるので、横1600px・1枚300KBくらいまでが目安
- プロフィールのアイコンは **正方形（800×800px）**。丸く切り抜いて表示します

---

## 5. デザインのルール

| | |
|---|---|
| 色 | 背景 `#fdf6f8`（ほぼ白のうすピンク）／帯 `#fbe3ec`／ボタン `#f9d3e0`／タグ `#fdeef3`／星 `#fff4cf`／線・文字 `#1d1d1f`。濃いピンクと水玉は使わない |
| 英字 | Montserrat ExtraBold Italic（黒・ふちどりなし） |
| 日本語 | Noto Sans JP |
| カード | 白／上下にうすピンクの帯／右上に丸い「L」／ブラウザ枠（☆＋クリーム色の検索バー）の中にサムネ／#タグ → 作品名 → 説明 → ボタン |
| 線 | 黒 1.5px |
| 動き | 押すと少し小さくなる・「カチッ」と鳴る（右上で♪ON/OFF）・スクロールでカードがぽんっと出る・星がときどきキラッ |

参考にしたもの：韓国のまとめ投稿カード（上下ピンクの帯・ブラウザ枠・#タグ）

---

## 6. 小ネタ（かくしネタ）の場所

- 左上の「L」バッジ → あいさつが出る
- Profile の「円周率をいっぱいいうこと。」→ 円周率がずらずら出る
- Profile のフグ → ぷくっとふくらんで「こわい…」
- ウィンドウの × → ゆれて「閉じないで〜！」
- Dock の TRASH → 「ボツ名前フォルダ」（作品の昔の名前）

---

## 7. 作品一覧（APP / GAME / WEB）

公開ページはすべて誰でも見られます。リポジトリはすべて https://github.com/lion-240 の中にあります。

### APP
| 作品 | 公開URL | リポジトリ |
|---|---|---|
| me:mo（代表作） | https://lion-240.github.io/memo/ （女性版 /women/・男性版 /men/） | memo |
| クソ特技爆増委員会 | https://lion-240.github.io/tokugi-bakuzou/ | tokugi-bakuzou |
| ぽけぽち | https://lion-240.github.io/pokepochi/ | pokepochi |
| すすログ | https://lion-240.github.io/susulog/ | susulog |
| 天使の足跡 | https://lion-240.github.io/tenshi-no-ashiato/ | tenshi-no-ashiato |

### GAME
| 作品 | 公開URL | リポジトリ |
|---|---|---|
| ぎょうざをつくろう | https://lion-240.github.io/gyoza/ | gyoza |
| みみを守れ！ | https://lion-240.github.io/mimi-wo-mamore/ | mimi-wo-mamore |

### WEB
| 作品 | 公開URL | リポジトリ |
|---|---|---|
| むちゃわかる麻雀 | https://lion-240.github.io/mucha-wakaru-mahjong/ | mucha-wakaru-mahjong |
| 西鎌倉二ヨンマル | https://maxi-mieux.com/ | （お店のサイトとして公開中） |
| これだけスポーツルール | まだ作っていない | ― |

※ COS♡MEMO（cosmemo）と FACELOG（facelog）のリポジトリは、me:mo に合体したので更新していません。

- ポートフォリオ（このサイト）：https://lion-240.github.io/ ／ リポジトリ lion-240.github.io
- me:mo 説明資料：https://claude.ai/artifact/XiuHfwBtmiYkuTP365jYqj

---

## 8. 作品を直すときの手順（全リポジトリ共通）

**GitHubにあるファイルが「本物」です。** Claude の中にある古い版を直しても、公開中のサイトは変わりません。

### いちばんかんたんな方法（ブラウザだけ）
1. github.com で直したい作品のリポジトリを開く
2. 直したいファイル（例：index.html）を開いて、右上のえんぴつマーク ✏️ を押す
3. 書きかえて、右上の「Commit changes...」→ もう一度「Commit changes」
4. 1〜2分待つと、公開URLにも反映される（反映されないときはページを再読み込み）

### Claude に直してもらうとき
1. パソコンの `Documents\portfolio` の中の作品フォルダを、Claude デスクトップアプリの「Add folder」でつなぐ
2. 「ぎょうざの○○を直して」と頼む → フォルダのファイルが書きかわる
3. リポジトリの「Add file → Upload files」で、書きかわったファイルをドラッグ＆ドロップして「Commit changes」

### 気をつけること
- 2人で同じファイルを同時に直さない（どっちを直すか先に決める）
- 直す前に、GitHub の最新ファイルを手元に持ってくる（古いファイルで上書きしない）
- 失敗しても、各ファイルの「History」から前の版に戻せます

---

## 9. 一緒に作業する人へ

- GitHub アカウント **ito720** を、上の全リポジトリに編集者（Collaborator）として招待しています
- 招待メールの「Accept invitation」を押すと、編集できるようになります
- 最初に、どれか1つの README に1文字足して「Commit」できるか試してみてください

---

## 10. まだ残っている作業（2026年12月9日時点）

- [ ] me:mo の完成サムネに差し替え（今は女性版・男性版の画面を並べた仮の絵）
- [x] 「みみを守れ！」のサムネと説明文
- [ ] 西鎌倉二ヨンマルのサムネ
- [ ] これだけスポーツルール（まだ作っていない）
- [ ] Profile のアイコン写真と Contact の連絡先
- [ ] クリック音を最終決定する（今は「カチッ」）
- [ ] 全アプリの改善
