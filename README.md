# 1D4DD ウェブサイト（https://1d4dd.com）

作家・津久井五月の公式サイトのソースです。
**新しいチャットで Claude に修正を頼むときは、最初にこの README.md を読ませてください。**
サイトの構成、表記ルール、よくある修正の手順をここにまとめています。

---

## 1. 全体の仕組み

- ビルド不要の静的サイト（HTML と CSS だけ）。JavaScript は使っていません。
- ファイルを GitHub リポジトリに置き、**GitHub Pages** で公開しています。
  リポジトリのファイルを更新すると、1〜数分で https://1d4dd.com に反映されます。
- ドメイン（1d4dd.com）は **Squarespace** で取得・管理しています。
  DNS は Squarespace の管理画面で GitHub Pages を向いています（下の「8. 公開・ドメインの設定」）。
- メール（tsukui［at］1d4dd.com、Google Workspace）も同じドメインの DNS（MX レコードなど）で動いています。
  **DNS を触るときは MX レコードに手を付けないこと。**

## 2. ファイル構成

```
/
├── index.html          トップページ（プロフィール・新刊・主な作品・主なクライアントワーク）
├── works/index.html    全作品リスト（https://1d4dd.com/works/）
├── 404.html            存在しないURLを開いたときのページ
├── favicon.ico         古いブラウザ向けのアイコン（16・32・48px入り）
├── assets/
│   ├── style.css       全ページ共通のスタイル（色・余白・部品）
│   ├── favicon.svg     ブラウザのタブのアイコン（灰色の角丸に、オレンジの「D」）
│   ├── apple-touch-icon.png  iPhoneのホーム画面などに使う 180×180px のアイコン
│   └── images/         画像の置き場所（profile.jpg＝プロフィール写真、ogp-33c-4.jpg＝SNS共有用画像、ogp.png＝同じく文字だけの版（予備）。書影もここへ）
├── sitemap.xml         検索エンジン向けのページ一覧（ページを増やしたら追記し、lastmod を更新）
├── robots.txt          検索エンジン向けの設定（全ページ許可・サイトマップの場所）
├── CNAME               GitHub Pages 用の独自ドメイン設定（中身は 1d4dd.com）
├── .nojekyll           GitHub Pages の自動変換を止めるための空ファイル（消さない）
└── README.md           このファイル
```

ヘッダーとフッターは各HTMLに直接書いています（共通化の仕組みはなし）。
**style.css を変えたら**、index.html・works/index.html・404.html の `<link rel="stylesheet" href="/assets/style.css?v=…">` の `v=` の値（日付など）を3ファイルとも新しくする。こうしないと、見る人のブラウザに古い CSS が残り、表示が崩れることがある。
**ヘッダー・フッターを変えるときは index.html と works/index.html の両方を直す。**

## 3. デザインの基本（assets/style.css の :root）

| 用途 | 変数 | 値 |
|---|---|---|
| 背景 | `--bg` | `#454F55` |
| 基調色（ロゴ・見出し） | `--accent` | `#FF963A` |
| 本文 | `--text` | `#FFB577` |
| 補足（日付・媒体名・タグ） | `--sub` | `#E8C9AC` |
| 区切り線 | `--line` | `rgba(255,150,58,0.3)` |
| 差し色（リンク下線・矢印・ボタン枠） | `--link` | `#74CBCB` |
| 文章ブロックの最大幅 | `--measure` | `640px` |

- 書体は Noto Sans JP（Google Fonts）。
- オレンジ・太字の見出し類（ロゴ・筆名・「主な作品」などの見出し・全作品リストの年・新刊の書名）はすべて 22px に揃える。
- index.html の `<head>` 末尾に、検索エンジン向けの人物情報（JSON-LD）がある。プロフィール文を変えたら、ここの説明・受賞歴なども合わせて直す。公表前の情報は書かない。
- 検索・SNS用の題名は「津久井五月｜1D4DD」（全作品リストは「全作品リスト｜1D4DD」）。説明文はプロフィール文の作風の一文を使う。
- ファビコンは `--bg` の灰色の角丸四角に、`--accent` のオレンジで Noto Sans JP Bold の「D」を1文字（輪郭データ化済み）。変えるときは favicon.svg・favicon.ico・apple-touch-icon.png の3つを揃えて作り直す。
- 配色は暗い版のみ（明るい版は作らない方針）。
- スマホ（幅600px以下）ではヘッダーのナビゲーションとプロフィール写真を非表示にし、書影は画面幅いっぱいに表示。
- `hidden` を付けた要素は、CSS で display を指定していても必ず非表示になる（style.css の `[hidden]`）。
- プロフィール写真（assets/images/profile.jpg、600×600px）は、**現在は非表示**（index.html の `<img hidden class="profile__photo" …>`）。`hidden` を消せば、プロフィール文の右に160px四方で表示される（プロフィール文の幅はその分狭くなる）。写真の余白も大事なので、切り抜きや色の加工はしない。
- プロフィール文は両端揃えで、本文の全幅（新刊紹介・作品リストの罫線と同じ幅）を使う。PC では3行。写真を表示に戻すと、その分だけ幅が狭くなり行数が増えるので、見え方を確認する。
- 連絡先（contact・X）は見出しの幅をそろえ、コロン「：」の位置を縦にそろえている（`<dl class="profile__contact">`）。行を足すときは `<dt>見出し</dt><dd>：内容</dd>` の形で。
- 新刊紹介は本文の全幅（作品リストの罫線と同じ幅）を使う。
- 新刊の書影は、PC（幅960px以上）では下端がボタンの下端と揃う大きさ（幅319.5px）。縦横比は画像と同じ 1200:1729 にして、端が切れないようにしている（style.css の `.newbook__cover` の `aspect-ratio`）。紹介文の行数が変わるとずれるので、style.css の `.newbook__cover { flex-basis: 319.5px; }` を調整する。幅601〜959pxでは240px。クライアントワークの説明文は、下のリストの罫線と同じ幅（本文の全幅）で折り返す。

## 4. 表記ルール

- **括弧**：書籍・雑誌・アンソロジーなど本の題名は『』、作品（短篇・記事・連載）は「」。
  例外：トップページの新刊欄の大きな書名だけは『』を付けない。
  例外：「ARTIFITECTS：模造建築家回顧録」は連載なので「」。
- **並び順**：どのリストも新しい順（上が最新）。
- **リンク**：オンラインで読める作品だけ、題名にリンクを付ける。
  例外：トップの「主な作品」の長篇は、題名に出版社（早川書房）の作品ページへのリンクを付け、3行目にあらすじ（`<p class="row__desc">`）を載せる。
  題名に水色の下線、直後に水色の「↗」。リンクは新しいタブで開く。
  サイト内ページへの移動は「→」「←」。
- **形式のタグ**：小説・エッセイ・展示作品などの種類は、題名の後ろに小さな枠付きタグで示す。
- **区切り記号**：スラッシュは半角「/」。全角「／」は使わない。
  行の中で区切るときは `<span class="sep">/</span>` と書くと、前後に適度な余白が入る。
- **名義**：津久井悠太名義の仕事は、媒体名・企業名の行の末尾に「/ 津久井悠太名義」（トップ）または「。津久井悠太名義」（全作品リスト）と添える。
- **ルビ**：全作品リストでは［］で残す（例：「友愛決定境界［フラターナル・ディシジョン・バウンダリ］」）。
  トップページの「主な作品」ではルビを付けない。
- **SFマガジン**：表記は「SFマガジン」に統一（「S-Fマガジン」とはしない）。
- **メールアドレス**：迷惑メール対策のため「tsukui［at］1d4dd.com」と表記し、リンクにしない。
- **日付**：トップページは「2025.06」、連載など期間があるものは「2023.04–」。
  全作品リストは年の見出しの下に「6月」。

## 5. よくある修正の手順

### 5-1. 作品を追加する

1. **全作品リスト**（works/index.html）の該当する年の `<ul class="rows rows--month">` に1行追加する。
   その年の見出しがなければ、`<section>` ごと新しく作って一番上（新しい年が上）に置く。
2. **トップページにも載せる代表作**なら、index.html の「主な作品」の該当グループ（長篇／中篇・短篇／ノンフィクション）に追加する。
3. **クライアントワーク**なら、index.html の「主なクライアントワーク」に追加し、全作品リストにも載せる。

行の書き方（コピーして使う）：

```html
<!-- リンクなし（全作品リスト） -->
<li class="row"><span class="row__date">5月</span><div class="row__body"><p>「作品名」</p><p class="row__meta">『掲載誌・書名』（出版社）</p></div></li>

<!-- リンクあり＋タグ（全作品リスト） -->
<li class="row"><span class="row__date">3月</span><div class="row__body"><p><a href="https://example.com/" target="_blank" rel="noopener"><span class="ul">「作品名」</span><span class="ar" aria-hidden="true">↗</span></a><span class="tag">エッセイ</span></p><p class="row__meta">ウェブメディア「〇〇」（運営会社）</p></div></li>

<!-- トップページ「主な作品」 -->
<li class="row"><span class="row__date">2025.06</span><div class="row__body"><p>「作品名」</p><p class="row__meta">SFマガジン 2025年8月号</p></div></li>

<!-- トップページ「主なクライアントワーク」（タグは形式、2行目はクライアント名） -->
<li class="row"><span class="row__date">2026.04</span><div class="row__body"><p><a href="https://example.com/" target="_blank" rel="noopener"><span class="ul">「作品名」</span><span class="ar" aria-hidden="true">↗</span></a><span class="tag">小説</span></p><p class="row__meta">クライアント名</p></div></li>
```

### 5-2. 新刊の書影を入れる

1. 画像を `assets/images/` に置く（例：`assets/images/cover.jpg`。横幅 960px 程度、JPEG）。縦横比が前の書影と違うときは、style.css の `.newbook__cover` の `aspect-ratio` と、PC用の幅も合わせて直す。
2. index.html の新刊欄で、次の行を
   ```html
   <div class="newbook__cover is-placeholder">No Image</div>
   ```
   次のように置き換える（`is-placeholder` を外す）。
   ```html
   <div class="newbook__cover"><img src="/assets/images/cover.jpg" alt="『（書名）』書影" width="600" height="860"></div>
   ```
   書影は装丁家・出版社の著作物でもあるので、掲載前に担当編集者に確認する。

### 5-3. 新刊のボタンを使えるようにする

リンク先が決まったら、`<span class="btn is-disabled" aria-disabled="true">…</span>` を次の形に置き換える。

```html
<a class="btn" href="https://（出版社の本のページのURL）" target="_blank" rel="noopener">出版社のページ<span class="ar" aria-hidden="true">↗</span></a>
```

### 5-4. 新刊が刊行されたら

- 新刊欄の日付（`newbook__date`）・書誌（判型・ページ数・定価）・紹介文を確定版にする。
- 次の新刊が出たら、新刊欄を差し替え、前の本は「主な作品」と全作品リストに残す。
- プロフィール文の刊行に関する一文も見直す。

### 5-5. 新刊欄の表示・非表示と、情報が出るまでの「TBA」表示

**現在（2026年12月時点）は、新刊欄（とナビの「新刊」）を表示しています。**
『33℃の骸』（早川書房、2027年1月刊行）の書名・出版社・刊行月・紹介文・書影（帯付き）は反映ずみ。
判型・ページ数・定価は載せない方針（書誌の行は出版社のみ）。公表前の情報は、このリポジトリが公開されているため書かないこと。

| 場所 | 現在の表示 | 変えるとき |
|---|---|---|
| 新刊欄の書影 | 帯付きの書影（assets/images/cover-33c-obi.jpg） | 画像を差し替える（5-2） |
| 新刊欄の書名 | 『』を付けずに「33℃の骸」とだけ表示（新刊欄のみの例外。ほかの場所では『』を付ける） | — |
| 新刊欄のボタン | 「出版社サイトへ」1つだけ。早川書房の作品ページにリンク済み | ボタンを増やすときは 5-3 の形で |

プロフィール文には「27年1月、長篇第二作となる『33℃の骸』を刊行。」を入れてある。

**新刊欄を表示する・隠す**には、次の3か所の `hidden` を外す・付ける（中身は残り、表示だけが切り替わる）。

| ファイル | 該当箇所 |
|---|---|
| index.html | `<section class="section" id="novel">` → `<section class="section" id="novel" hidden>` |
| index.html | ヘッダーのナビ `<a href="#novel">新刊</a>` → `<a href="#novel" hidden>新刊</a>` |
| works/index.html | ヘッダーのナビ `<a href="/#novel">新刊</a>` → `<a href="/#novel" hidden>新刊</a>` |

注意：`hidden` は表示を消すだけで、HTMLのソースを見れば中身は読める。まだ公にできない情報は、`hidden` に頼らず文言そのものを伏せること。

## 6. 未確定・今後の作業（TODO）

- SNS共有用画像（OGP、1200×630px）は、帯なし書影入りの `assets/images/ogp-33c-4.jpg` を設定済み（文字は中央揃え、書体は Noto Serif JP の極太。サイト本体の書体とは別）。差し替えるときは、SNS側に古い画像が残らないよう**別のファイル名**で置き、index.html と works/index.html の `og:image`・`og:image:alt` を両方直す。
- 現在、未着手の作業はなし。

## 7. Claude に修正を頼むときの進め方

- GitHub リポジトリ（`tsukui-itsuki/1d4dd`）を Claude のチャットに追加（接続）して、「README.md を読んでから、〇〇を直して」と頼む。
  Claude が修正を `main` に保存（コミット・プッシュ）すると、GitHub Pages が自動で公開し直す。
- 文字の誤りなど小さな修正は、GitHub の画面でファイルを開き、鉛筆アイコンから直接編集してもよい。
- 変更の履歴は GitHub に残るので、問題があれば以前の状態に戻せる。
- 修正後は、PC幅とスマホ幅の両方で表示を確認する。

## 8. 公開・ドメインの設定（記録）

GitHub Pages（Settings → Pages）
- Source：Deploy from a branch ／ Branch：`main`、フォルダ：`/ (root)`
- Custom domain：`1d4dd.com`、Enforce HTTPS：オン

Squarespace の DNS レコード（ウェブサイト用）
| 種類 | ホスト | 値 |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | tsukui-itsuki.github.io |

ドメインの DNS は **Squarespace**（account.squarespace.com → ドメイン → 1d4dd.com → DNS設定）で管理。
メールは Google Workspace で、MX・SPF（TXT @）・DKIM（TXT google._domainkey）の3行がメール用。

そのほかの TXT レコード（所有確認用。消さないこと）
| 種類 | ホスト | 値 | 用途 |
|---|---|---|---|
| TXT | `_github-pages-challenge-tsukui-itsuki` | （GitHub が発行した確認コード） | GitHub Pages のドメイン所有確認 |
| TXT | @ | `google-site-verification=…` | Google Search Console の所有確認 |

※ @ には TXT が2つ（SPF と Search Console）並ぶが、それで正しい。どちらかを消すとメールの到達か Search Console の確認に影響する。

Google Search Console
- プロパティ：ドメイン `1d4dd.com`（上の TXT で確認済み）
- サイトマップ：`https://1d4dd.com/sitemap.xml` を送信済み

※ MX レコード（メール用）は変更しない。
