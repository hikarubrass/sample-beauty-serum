# デザインガイド: 【制作サンプル】MIZUNOHA モイストセラム 初回お試しLP

- 作成: 2026-10-25
- ファーストビュー案: `design/first-view-v2.html`（PNG: `first-view-v2-sp.png` / `first-view-v2-pc.png`）。`first-view.html` は初版（v2 で価格の折り返しとテクスチャーの形を直した）
- 実装はこのガイドと `first-view-v2.html` の CSS をそのまま基準にする
- **2026-10-25 追記: v3 を作成。最新の基準は `first-view-v3.html` と、末尾の「8. v3 の変更」。1〜7 と食い違うところは 8 を優先する**

---

## 1. トーン
**静かで、みずみずしく、きちんとしている。** 朝の洗面台の白い光と、水面の淡い青緑。余白を大きくとり、和文の明朝の縦書きでキャッチを置く「和のスキンケアブランド」の佇まい。

理由: ターゲットは仕事で忙しい30〜40代の女性。派手な「◯%OFF」系のLPに疲れている人に、誠実さ（定期縛りなし・誇大な数字なし）を見た目でも伝えたい。ブランド名「ミズノハ（水の葉）」から、水（うるおい）と葉（すこやかさ）をモチーフにする。テンプレート感を消すため、縦書きのキャッチ・欧文のロゴタイプ・SVGで描いたボトルで「ブランドとして作り込んだ」印象を出す。

## 2. カラー

```css
:root {
  --color-main: #2e5e63;        /* 水草色。ブランド・見出しの強調・バッジ・アイコン */
  --color-main-pale: #e3eeee;   /* 淡い水色の面（背景の円・セクション背景） */
  --color-accent: #efe4d6;      /* 素肌のベージュ。面・飾り・ボトルのキャップ */
  --color-accent-text: #7a573c; /* ベージュ系の文字（ラベル・小見出しの英字など） */
  --color-cta: #a94a32;         /* 行動ボタン専用。ほかの用途に使わない */
  --color-cta-hover: #923e29;
  --color-text: #2b3a3c;        /* 本文・見出し */
  --color-text-sub: #5d6b6c;    /* 補足・注釈 */
  --color-bg: #f7f4ef;          /* ページの地（生成りの白） */
  --color-surface: #ffffff;     /* カード */
  --color-border: #d9dfdd;      /* 区切り線・枠 */
  --color-band: #e9e4dc;        /* 制作サンプルの帯 */
  --color-band-text: #4f5c5d;
}
```

| 組み合わせ | コントラスト比 | 判定 |
|---|---|---|
| 本文 `#2b3a3c` / 地 `#f7f4ef` | 10.79 | AA |
| 本文 `#2b3a3c` / 白 | 11.84 | AA |
| 本文 `#2b3a3c` / ベージュ `#efe4d6` | 9.44 | AA |
| メイン `#2e5e63` / 地 `#f7f4ef` | 6.61 | AA |
| メイン `#2e5e63` / 淡い水色 `#e3eeee` | 6.12 | AA |
| 白 / メイン（バッジ） | 7.25 | AA |
| 白 / ボタン `#a94a32` | 5.66 | AA |
| 白 / ボタンのホバー `#923e29` | 7.13 | AA |
| 補足 `#5d6b6c` / 地 `#f7f4ef` | 5.06 | AA |
| 補足 `#5d6b6c` / 白 | 5.55 | AA |
| 補足 `#5d6b6c` / 淡い水色 `#e3eeee` | 4.68 | AA |
| ベージュ文字 `#7a573c` / ベージュ `#efe4d6` | 5.14 | AA |
| 帯の文字 `#4f5c5d` / 帯 `#e9e4dc` | 5.49 | AA |

- ボタンの煉瓦色（`--color-cta`）は、青緑とベージュの画面の中でいちばん目立つ補色。**ボタン以外（見出し・アイコン・バッジ・リンク）には使わない**
- 「定期縛りなし」のバッジはメインの水草色（ボタンと色を分ける）

## 3. フォント

Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600&family=Noto+Sans+JP:wght@400;500;700&family=Noto+Serif+JP:wght@500;600&display=swap" rel="stylesheet">
```
- 本文・ボタン・価格: `Noto Sans JP`（基本）
- キャッチコピー・セクション見出し（h2）: `Noto Serif JP` 500（明朝で品よく。太くしすぎない）
- ロゴ・英字の小見出し（MOIST SERUM・セクションの英字ラベル）: `Cormorant Garamond` 600、字間 0.2〜0.28em
- 和文は読みやすさ優先。明朝は見出しだけ、本文は必ずゴシック

| 用途 | スマホ（390px） | PC（1440px） |
|---|---|---|
| h1 キャッチ（縦書き・明朝） | 34px / 500 / 行の高さ 1.55 / 字間 0.14em | 52px / 500 / 1.5 / 0.14em |
| h2 セクション見出し（明朝） | 24px / 500 / 1.6 / 0.06em | 34px / 500 / 1.6 / 0.06em |
| h3 小見出し（ゴシック） | 17px / 700 / 1.6 | 20px / 700 / 1.6 |
| 英字ラベル（h2の上・Cormorant） | 13px / 600 / 字間 0.24em / `--color-accent-text` | 15px |
| 本文 | 15px / 400 / 1.9 | 16px / 400 / 2.0 |
| リード・サブコピー | 14px / 400 / 1.85 | 16px / 400 / 2.0 |
| 価格 | 26px / 700（「（税込）」は13px） | 32px / 700 |
| ボタン | 16px / 700 / 字間 0.06em | 18px / 700 |
| 注釈（※個人の感想 など） | 12px / 400 / 1.6 / `--color-text-sub` | 13px |

- **注釈を12px未満にしない**（「※架空の内容です」「定期購入ではありません」は読める大きさで）
- お客様の声の「架空の内容です」の注記は 14px / 500（PC 15px）で、通常の注釈より大きくする

## 4. 余白・幅（8の倍数）

| 項目 | スマホ | PC |
|---|---|---|
| セクションの上下の余白 | 80px | 128px |
| 見出しと本文の間 | 32px | 48px |
| コンテンツの最大幅 | 100% | 1200px（文章だけのブロックは 720px） |
| 左右の余白 | 24px | 64px |
| カードの内側の余白 | 24px 20px | 32px |
| カード同士の間 | 16px | 24px |

- 切り替えは 1024px（それ未満はスマホの組み方。768〜1023px は左右の余白を 40px にする）

## 5. パーツ

### 行動ボタン（`.btn-cta`）
- 背景 `--color-cta`、文字は白 16px/700（PC 18px）
- 高さ 56px（PC 64px）、スマホは幅100%、PCは文字に合わせて左右 28px の余白（最小幅 360px）
- 角丸 999px（丸いピル形）
- 影 `0 8px 24px rgba(169,74,50,.28)`
- 右端に白20%の丸の中の「>」矢印（22px）
- ホバー: 背景 `--color-cta-hover`・上に2px浮く・影を少し強く（`.2s`）
- フォーカス: `outline: 3px solid var(--color-main); outline-offset: 3px`
- ボタンの真下に必ず「定期購入ではありません」の一文（12px・中央寄せ）

### バッジ「定期縛りなし」（`.badge`）
- 背景 `--color-main`・白文字 13px/700・高さ 28px・角丸 999px・左にチェックの線アイコン
- お試しカードの左上に、カードの縁から半分はみ出して載せる（`top: -14px`）
- ボタンがある場所（ファーストビュー・お試しセット・最後の呼びかけ・追従ボタンの上）には必ず添える

### お試しカード（`.offer`）
- 白・角丸 16px・影 `0 8px 32px rgba(46,94,99,.10)`・枠線なし
- 中身の順番: バッジ → 一言（まずは7日分…）→ 「初回お試しセット（7日分）」＋「送料無料」の枠付きラベル → 価格 → ボタン → 注記

### 送料無料ラベル
- 文字・枠ともに `--color-main`、12px/500、枠 1px、角丸 4px

### セクション見出し
- 上に英字ラベル（Cormorant・`--color-accent-text`・例: `CONCERNS` `SOLUTION` `A DAY` `INGREDIENTS` `HOW TO USE` `VOICES` `TRIAL SET` `FAQ`）
- その下に和文の明朝 h2。中央寄せ（スマホ・PCとも）
- 見出しの下に、葉のしずくマーク（ロゴのマーク・16px・`--color-main`）を1つ置く。線や装飾を足しすぎない

### 強調のマーカー
- キャッチの「やわらかい。」のように、要の言葉は `--color-main` の文字＋淡い水色のマーカー（`rgba(201,224,225,.75)`）。横書きの見出しでは下側40%に引く。**1セクションに1か所まで**

### カード（ポイント・こだわり・お客様の声）
- 白・角丸 16px・影は `--shadow-card`（弱め）。枠線は使わない
- アイコンは線のアイコン（SVG・線の太さ 1.5px・`--color-main`）。中を淡い水色の円（56px）にする

### 背景の飾り
- 淡い水色の大きな円＋細い波紋の線（`rgba(46,94,99,.08〜.14)` の 1px の円）＋ベージュの円。セクションごとに位置を変えて、ページ全体で水面のリズムを出す
- 交互にセクションの背景を `--color-bg` と白（または `--color-main-pale` を40%程度に薄めたもの）で切り替える

### ロゴ
- 葉のしずくマーク（SVG・`first-view-v2.html` のヘッダーにある）＋「MIZUNOHA」（Cormorant Garamond 600・字間0.28em）。色は `--color-main`

### 画像（ボトル・テクスチャー）
- 写真は使わず、`first-view-v2.html` の **SVG（ボトル・とろみのひとすくい）を流用する**（SVGで描いたオリジナル。外部素材なし）
- 画像の近くに「※画像はイメージです」（10〜11px でも可。ただしコントラストは守る）

## 6. セクションごとのレイアウト

1. **ファーストビュー**: `first-view-v2.html` のとおり
   - 最上部に「SAMPLE 制作サンプル｜架空の商品です」の帯（高さ28px、PC 32px）。ヘッダーは固定しない
   - スマホ: 左に縦書きのキャッチ（右の列にラベル「忙しい毎日の、保湿美容液」）、右にボトル → 商品名 → サブコピー → お試しカード。**390×844 の1画面にボタンと注記まで入る**
   - PC: 3列（縦書きキャッチ 168px ／ 文章とお試しカード 432px ／ ボトル）。1440×900 で全部見える
2. **悩み・共感**: 背景は白。見出しのあと、チェックリスト5つを白〜淡い水色のカード1枚にまとめる（各行の左に `--color-main` の丸いチェックの線アイコン、行の間に 1px の `--color-border`）。その下に本文4行を中央寄せ。スマホ・PCとも1列（PCは幅720px）。目立たせるもの: チェックリスト
3. **解決策（商品の紹介）**: 背景 `--color-bg`。スマホは ボトルのSVG（大きめ・背景に水色の円）→ 見出し → 本文。PCは2列（左にボトル＋テクスチャー、右に見出しと本文）。「ひと塗り足すだけ」はマーカーで強調
4. **ベネフィット（使ったあとの1日）**: 背景は淡い水色（`--color-main-pale`）。朝・日中・夜の3ブロックを時間の流れの線（縦の細い線＋丸の点）でつなぐ。スマホは縦に3段（左に時間の線、右に内容）、PCは横3列（上に横の線）。各ブロックの頭に英字（MORNING / DAYTIME / NIGHT）＋太陽・雲・月の線アイコン。「やわらかく」をマーカーで強調。注記は最後に小さく
5. **こだわり（成分・使用感）**: 背景 `--color-bg`。カード3枚（スマホ縦1列、PC横3列）。成分カードは「ヒアルロン酸Na（保湿成分）」のように**成分名と（保湿成分）を同じ大きさ・同じ行**で書く（括弧だけ小さくしない）。2枚目にテクスチャーのSVGを小さく入れる
6. **使い方**: 背景は白。3ステップ。番号は Cormorant の大きな数字（40px・`--color-accent-text`）＋線のアイコン（ボトル・手のひら・顔）。スマホは縦に3段（ステップの間に下向きの細い線）、PCは横3列（間に横の細い線）
7. **お客様の声（架空）**: 背景 `--color-bg`。見出しのすぐ下に「※サンプル表示のため、以下はすべて架空の内容です。実在の人物の声ではありません。」を、ベージュの面（`--color-accent`）の帯に入れて 14px/500 で目立たせる。カード3枚（スマホ縦1列、PC横3列）。**顔写真・シルエット・イニシャルのアイコンは使わない**。カードの上部に「30代・会社員（架空）」のラベル（`--color-accent-text`・13px）と、大きな引用符（Cormorant の “ ・`--color-main-pale` より少し濃い色）だけ
8. **お試しセットの内容**: 背景は淡い水色。中央に白いカード（PCは幅720px）。左上に「定期縛りなし」バッジ、中にボトルの小さなSVG＋条件の表（項目名は `--color-text-sub`、行の間に 1px の線）。「お届け: 1回のみ（定期購入ではありません）」の行は太字・`--color-main`。表の下にボタン、その下に注記
9. **よくある質問**: 背景は白。アコーディオン（`<details>`）。Q は `--color-main` の Cormorant の「Q」＋質問（16px/500）、右端に＋/−。最初の質問は開いた状態。PCは幅720px
10. **行動の呼びかけ**: 背景は淡い水色＋大きな波紋の円（ファーストビューと同じモチーフで締める）。見出し「夕方の肌まで、やわらかく。」を明朝で（PCは縦書きにしてもよい。スマホは横書き）。本文2行 → バッジ → ボタン → 注記
11. **フッター**: 背景 `--color-text`（濃い墨色）、文字は白と `#c9d3d3`（コントラストは各自確認・4.5以上）。制作サンプルの表示は 14px で目立つように枠で囲む。リンク、表示のルール、制作者の表記
- **スマホの追従ボタン**: ファーストビューのボタンが画面から出たら、画面の下に追従ボタンを出す（高さ 56px のボタン＋上に「定期縛りなし・1,100円（税込）」の1行、背景は白の帯＋上に弱い影）。お試しセット・最後の呼びかけのボタンが見えている間は隠す。PCでは出さない

## 7. 実装の注意点
- **縦書きのキャッチ**: `writing-mode: vertical-rl`。ラベル（p）とキャッチ（h1）を同じ縦書きの箱に入れると、右から ラベル → 1行目 → 2行目 の順に並ぶ。改行は「夕方の肌まで、」「やわらかい。」の位置で `<br>` を入れる。句読点が縦書き用の位置になっているか（右上に寄るか）を確認する
- **ボタンの色はボタンだけ**。リンクの文字色は `--color-main`
- **文言はコピーどおり**。効能の表現（化粧品の56項目の範囲）に関わるので、デザインの都合で言い換えない・省かない。「（保湿成分）」「※個人の感想です」「架空」の注記は消さない
- 「制作サンプル」の表示は、最上部の帯・お客様の声・価格の注記・フッターの4か所
- 画像はすべてインラインSVG（外部の写真素材は使わない）。SVGには `aria-hidden="true"`
- **スマホのスクリーンショット**: ヘッドレスChromeは、ウィンドウの幅を500px未満にできない（幅390を指定しても、中身は幅500で組まれて右が切れる）。スマホの確認は `design/sp-preview.html` のように、幅390px・高さ844pxの `<iframe>` でページを読み込むHTMLを書き出して確認する
- Webフォントは3書体（Noto Sans JP・Noto Serif JP・Cormorant Garamond）だけにする。`display=swap`
- アニメーションを付けるなら、スクロールで少し浮き上がる程度（`opacity` と `transform` だけ、0.6秒）。`prefers-reduced-motion` のときは止める

---

## 8. v3 の変更（2026-10-25）

- ファーストビュー案: `design/first-view-v3.html`
  - PNG: `first-view-v3-sp.png`（390×844。`design/sp-preview-v3.html` から書き出し）／`first-view-v3-pc.png`（1440×900）
  - 追従ボタンの見本: `first-view-v3-sticky-sp.png`（`design/sp-preview-v3-sticky.html` から書き出し。`first-view-v3.html#sticky` で表示）
- 変更の方針。1つ目: ボトル・とろみは SVG のイラストのまま、質を上げる。2つ目: 広告から来た人がファーストビューだけで「何が・いくらで・どんな条件で試せるか」分かる販売用LP寄りにする
- **変えないもの**: トーン（静か・みずみずしい・きちんとした和のスキンケア）、縦書きの明朝のキャッチ、配色（水草色・ベージュ・生成り、ボタンは煉瓦色だけ）、フォント3書体、「制作サンプル」の帯

### 8-1. トーンの補足
- ブランドの静けさは「上半分（キャッチと商品ビジュアル）」で保ち、「下半分（お試しの条件）」は通販の商品ページのように **条件をはっきり大きく** 見せる。上は情緒、下は事実、と役割を分ける
- 条件ははっきり見せるが、**煽らない**。二重価格（通常◯円→◯円）・「今だけ」「残りわずか」・カウントダウン・No.1・満足度◯%・赤や黄色の派手な帯は使わない。条件パネルの色は水草色と淡い水色だけ

### 8-2. カラー（追加）
```css
:root {
  --color-cta-top: #b4553b;  /* ボタンの上側（グラデーション用）。ボタン以外に使わない */
  --shadow-offer: 0 16px 40px rgba(46, 94, 99, 0.16), 0 2px 6px rgba(46, 94, 99, 0.06);
  --shadow-btn: 0 10px 24px rgba(169, 74, 50, 0.34), 0 2px 4px rgba(169, 74, 50, 0.24); /* v2 の --shadow-btn を置き換え */
}
```
| 組み合わせ | コントラスト比 | 判定 |
|---|---|---|
| 白 / ボタン上側 `#b4553b` | 4.88 | AA |
| 白 / ボタン `#a94a32` | 5.66 | AA |
| 矢印 `#a94a32` / 白い丸 | 5.66 | AA（非テキストの3:1も満たす） |
| メイン `#2e5e63` / 淡い水色 `#e3eeee`（条件のタイル） | 6.12 | AA |
| 白 / メイン（条件パネルの見出しの帯） | 7.25 | AA |
| 本文 `#2b3a3c` / 白（価格） | 11.84 | AA |
| 補足 `#5d6b6c` / 白（「初回お試しセット」「（税込）」） | 5.55 | AA |

### 8-3. お試しの条件パネル（`.offer`。v2 のお試しカードを置き換え）
ファーストビュー・お試しセット（8）・最後の呼びかけ（10）で同じパーツを使う。
- 白・角丸 16px・`--shadow-offer`・`overflow: hidden`
- 中身の順番:
  1. **見出しの帯**（`.offer-head`）: 背景 `--color-main`、白文字、チェックの線アイコン＋「まずは7日分。定期縛りなしで試せます。」。高さ 32px／13px/700（PC 44px／15px）
  2. **セット名と価格の行**（`.offer-row`。左右に振り分け）
     - 左: 「初回お試しセット」12px/700 `--color-text-sub`（PC 14px）＋その下に「7日分」（Noto Serif JP 600・`--color-main`・数字 26px／「日分」15px。PC 34px／18px）
     - 右: 価格「1,100」Noto Sans JP 700・42px・字間 -0.01em（PC 58px）＋「円」20px（PC 26px）＋その下に「（税込）」12px（PC 13px）
     - 価格は `--color-text`。**煉瓦色にしない**（ボタンの色はボタンだけ）
  3. **条件のタイル**（`.terms`）: 3等分のタイル「送料無料」「定期縛りなし」「1回きり」。背景 `--color-main-pale`・文字 `--color-main` 13px/700（PC 15px）・高さ 40px（PC 50px）・角丸 8px・間 6px（PC 8px）。左に線のアイコン（トラック／丸にチェック／カレンダー。15px、PC 18px）
  4. **ボタン**（下の 8-4）
  5. **注記**: 「**定期購入ではありません。**1回きりのお届けです。」12px/500（PC 14px）・`--color-text`、前半を `--color-main` の太字。**ボタンのすぐ下（8px）に必ず置く**
- 内側の余白: 12px 16px（PC 20px 28px）。要素の間は 12px（PC 18px）
- v2 の「定期縛りなし」の飛び出したバッジは使わない（見出しの帯と条件のタイルが役目を引き継ぐ）
- お試しセット（8）のパネルでは、条件の表（価格・送料・お届け・お支払い・お1人さま1回まで）をタイルの下に足す。「※価格・内容は制作サンプルのための架空の設定です。」もここに入れる

### 8-4. 行動ボタン（`.btn-cta`。v2 から強めた）
- 高さ 60px（PC 72px）、スマホは幅100%、文字 17px/700・字間 0.03em（PC 20px）
- 背景は上から `--color-cta-top` → `--color-cta`（55%から下は `--color-cta`）の縦グラデーション
- 影 `--shadow-btn`＋上のふちに `inset 0 1px 0 rgba(255,255,255,.22)`（ふっくらした押せる形に見せる）
- 右の矢印: **白い丸（24px、PC 28px）の中に煉瓦色の「>」**（v2 は半透明の丸に白い矢印で弱かった）
- ホバー: 背景 `--color-cta-hover`（単色）・上に2px・影を強める。フォーカスは v2 と同じ
- 文言はコピーどおり（ファーストビュー「7日分のお試しセットを見てみる」）

### 8-5. スマホの追従ボタン（`.sticky-cta`。v2 の 6 の最後の項目を置き換え）
- 見本: `first-view-v3-sticky-sp.png`
- 画面の下に固定。高さ 76px（＋`padding-bottom: env(safe-area-inset-bottom)`）、背景 白97%、上に 1px の `--color-border` と影 `0 -6px 20px rgba(46,94,99,.12)`
- 左: 「1,100円」19px/700＋「（税込）」12px `--color-text-sub`、その下に「送料無料・定期縛りなし」12px/700 `--color-main`
- 右: ボタン「7日分を試してみる」高さ 52px・15px/700・左右の余白 20px/12px・白い丸の矢印 22px。形・色はメインのボタンと同じ
- 出すタイミング: ファーストビューのボタンが画面から出たら出す（`IntersectionObserver`）。お試しセット（8）と最後の呼びかけ（10）のボタンが見えている間は隠す。出し入れは下から 0.25 秒でスライド（`prefers-reduced-motion` のときはフェードなし）
- 追従ボタンの分、ページの最後（フッター）に `padding-bottom: 88px` を足して、フッターの文字が隠れないようにする
- PCでは出さない（1024px以上）
- 「定期購入ではありません」の文はバーに入りきらないため、バーの「定期縛りなし」で代える。押した先（お試しセットの内容・申し込み）で必ず「定期購入ではありません」が見えるようにする

### 8-6. 商品ビジュアル（SVG。v2 のボトルとテクスチャーを置き換え）
- `first-view-v3.html` の `<svg class="scene">`（viewBox 0 0 400 520）を、解決策（3）・お試しセット（8）でもそのまま使う。ボトルは `<g id="bottle">` に入れてあるので `<use href="#bottle">` で再利用できる（**同じページに2回以上置くときは id が重ならないように、2つ目以降は `<use>` で参照する**）
- 作り込んだ点（実装で消さない）
  - ガラス: ふちが濃く中が明るい横のグラデーション、白いふちの線＋内側の細い線（厚み）、底の厚いガラスと光の線
  - 中身: 縦のグラデーション＋左右のふちの暗さ（屈折）、液面（楕円の面と白いふち）、とろみの中の小さな気泡
  - 光: 左の長い映り込み（上から下に消える）、右の細い映り込み、窓（ソフトボックス）の四角い映り込み2つ
  - ポンプ: シャンパンゴールドのつや消しの金属、えりの細い筋、ノズルの先
  - ラベル: 紙の質感（ふちを少し暗く）、内側の細い枠線、葉のしずくマーク、MIZUNOHA／MOIST SERUM／保湿美容液／30 mL、細い罫線、ラベルの落ち影
  - ステージ: 水面（淡い楕円）、ボトルの映り込み（上下反転・下に消える）、接地の濃い影＋右奥の淡い影、ガラスを抜けた青い光（コースティクス）、波紋3重
  - とろみ: ベージュの小皿にのせたひとすくい（ハイライト・影）
  - 背景: 窓辺の葉の影（水草色 9%・ぼかし）。「水の葉」のモチーフ
- SVG のフィルター（`feGaussianBlur`）を使っている。表示が重いと感じたら、ぼかしを PNG/WebP に書き出して置き換えてよい（見た目は同じに）
- 近くに「※画像はイメージです」（10px、PC 11px）

### 8-7. ファーストビューのレイアウト（v3）
- スマホ（390×844）: 帯 28px → ヘッダー 52px（左右 20px）→ 上半分 318px（左に縦書きキャッチ、右に商品ビジュアル。SVG は幅 304px で右と上にはみ出して大きく見せる）→ 商品名 → サブコピー（「与えて、」のあとで改行）→ 条件パネル。**ボタンと注記まで 1 画面に入る**（下に約 60px の余り）
- PC（1440×900）: 3列（縦書きキャッチ 150px ／ 文章と条件パネル 500px ／ 商品ビジュアル）、間 56px、最大幅 1280px。サブコピーは PC でも「与えて、」のあとで改行する
- ヘッダーの高さ: スマホ 52px（v2 は 56px）、PC 76px（v2 は 80px）

### 8-8. v3 の実装の注意点
- 価格・条件の数字は、ファーストビュー・お試しセット・最後の呼びかけ・追従ボタンで **必ず同じ**にする（1,100円（税込）・送料無料・定期縛りなし・1回きり）
- 「今だけ」「限定」「残り◯個」「◯%OFF」、取り消し線の価格、カウントダウンは **入れない**
- 条件のタイルは3つまで。増やすときはデザインから見直す

## 9. 文字を大きくしたとき（2026-12-28）
ブラウザの文字の大きさの設定（125・150・200%）に合わせて、文字が大きくなるようにする。**ふつうの大きさの見た目は変えない。** 見本の画像: `large-text-200.png`（200%。左が320px、右が390px の最初の画面）

### 9-1. 考え方
- 長さは `px` から `rem` に変える（16で割る）。文字だけでなく、余白・高さ・絵の大きさも変える。1〜2px の線と `--shadow-*` は `px` のまま
- 切りかえの幅は `em` に変える。文字を大きくすると、画面が狭くなったのと同じ並びに自動で変わる

| いま | 変えたあと |
|---|---|
| `max-width:359.98px` | `22.4987em` |
| `max-width:374px` | `23.375em` |
| `min-width:768px` | `48em` |
| `max-width:1023px` | `63.9375em` |
| `min-width:1024px` | `64em` |

- これだけで足りないのは、画面の幅が文字の20倍より狭いとき。そこだけ **大きな文字の形**（`max-width:19.99em`）を使う。ふつうの大きさの320px はちょうど20倍なので、当たらない（320px より狭い画面では、ふつうの大きさでもこの形になる）

| | 100% | 125% | 150% | 200% |
|---|---|---|---|---|
| 320px | いまのまま | 大きな文字の形 | 大きな文字の形・狭い | 大きな文字の形・狭い |
| 390px | いまのまま | 大きな文字の形 | 大きな文字の形 | 大きな文字の形・狭い |
| 430px | いまのまま | いまのスマホの並び | 大きな文字の形 | 大きな文字の形・狭い |
| 768px | いまのまま | いまのスマホの並び | いまのスマホの並び | いまのスマホの並び |
| 1280px | いまのまま | いまのPCの並び | いまのタブレットの並び | いまのスマホの並び |

「狭い」は、幅が文字の14倍より狭いとき（`max-width:13.99em`）。

### 9-2. 大きな文字の形で決めたこと
| 所 | 決めたこと |
|---|---|
| キャッチコピー | 縦書きをやめて横書き。見出し → 絵 → 説明の順に縦に積む。大きさは `calc(.9375rem + 17px)`、幅375px 以上は `calc(1.5rem + 8px)`。「夕方の／肌まで、／やわらかい。」のかたまりで折る |
| 絵 | 文字に合わせて大きくしない。幅200px（375px 以上は220px、狭いときは160px）で中央。「※画像はイメージです」は絵の下 |
| 帯・ヘッダー | 高さを決めず、折り返す。店の名前は `calc(.5rem + 12px)`、字の間 .1em |
| 価格 | セットの名前・7日分・値段を縦に積み、左にそろえる。「（税込）」は入らないときだけ次の行へ |
| 送料無料などの3つ | 1列に積む。左にそろえる |
| 主なボタン | 文字は `.9375rem`。「7日分の／お試しセットを／見てみる」で折る。高さは60px 以上で、文に合わせてのびる。角丸28px。狭いときは矢印を出さない |
| 条件の表 | 項目名を上、中身を下に積む |
| 節の見出し | `calc(.625rem + 14px)`、字の間0。最後の呼びかけは `calc(.75rem + 16px)` |
| 使い方・1日の流れ | 絵と番号を上、文を下に。つなぎの線は出さない |

**見出しの大きさの上限**: 画面の幅だけの上限（`vw`・`min()`）は付けない。上の式は、文字を大きくするほど必ず大きくなる。

| 実際の大きさ | 100% | 125% | 150% | 200% |
|---|---|---|---|---|
| キャッチ 320px | 32 | 35.75 | 39.5 | 47 |
| キャッチ 390px | 32 | 38 | 44 | 56 |
| 値段の数字 320px | 42 | 52.5 | 54 | 72 |
| 値段の数字 390px | 42 | 52.5 | 63 | 72 |
| 主なボタン 320px | 14 | 18.75 | 22.5 | 30 |
| 主なボタン 390px | 17 | 18.75 | 22.5 | 30 |
| 節の見出し | 24 | 26.5 | 29 | 34 |

見出しと値段は2倍までは大きくしない。もとが大きく、「やわらかい。」の6文字を1行に入れるため。本文・ボタン・条件の文は、ほぼ設定のとおりに大きくなる。

### 9-3. 下に固定のボタン
- 大きな文字の形では、値段の文を外してボタン1行だけにする。高さは 2.75rem＋17px（125%で72px、150%で83px、200%で105px）
- **画面の高さの20%まで**: 高さが文字の16.5倍より低いとき（200%なら528px 未満）は出さない
- 大きな文字の形でない幅では、高さが文字の20倍より低いとき（ふつうの大きさなら320px 未満）は出さない
- 幅1024px 以上では、文字を大きくしてスマホの並びになっても出さない
- 出さないときは、ページの下の余白 `--sticky-space` も0にする

### 9-4. 折れ目
- 言葉のかたまりごとに `<span class="w">` で包む。`<wbr>` と `inline-block` は、読み上げの名前に空白が入るので使わない。間に空白や改行を入れない
- かたまりの並び全体を、もう1つの `<span>` で包む（ボタンなどの中では、包まないと1つずつ離れて並ぶ）
- `.w` が効くのは、文字を大きくしたときだけ。ふつうの大きさの折れ目は変えない
- 包む所（`／`がかたまりの切れ目）:
  - ボタン: 7日分の／お試しセットを／見てみる、7日分の／お試しセットを／申し込む、7日分を／試してみる
  - 帯・条件の頭: 制作サンプル｜／架空の商品です、まずは／7日分。／定期縛りなしで／試せます。、初回／お試しセット
  - 最初の画面: 忙しい／毎日の、／保湿美容液、夕方の／肌まで、（／やわらかい。）
  - 節の見出し: 乾燥の／サイン／かもしれません。、化粧水だけで／寝ちゃう／夜にも、／ひと塗りの／うるおいを。、うるおった／肌で、／1日を／はじめる。、毎日／使うものだから、／シンプルに。、使い方は、／化粧水の／あとに／ひと塗り。、お使い／いただいた／方の声、まずは／7日分から、／試して／みませんか。、よくある／質問、夕方の／肌まで、／やわらかく。
  - 悩みの一覧: 夕方、／ほおが／つっぱる、洗顔のあと、／肌が／ゴワっと／かたく／感じる、化粧水が／なじみにくい／気がする、疲れた夜は、／化粧水だけで／寝てしまう、美容液を／選ぶのに、／もう失敗／したくない
  - 小さな見出し: メイク前の／肌を／整える、乾燥から／肌を守る、ごわつき／がちな肌を、3つの／保湿成分、とろみなのに、／べたつきにくい、無香料・／無着色、朝晩の／2回が／おすすめです。
- いまある `.nw` は、大きな文字の形では `inline` に戻す

### 9-5. 足す CSS
`rem` と `em` に変えた `style.css` の **いちばん下** に、このまま足す。写しで動くことを確かめた。

```css
/* 言葉のかたまり。文字を大きくしたときだけ効かせる（ふつうの大きさでは、どちらの条件にも当たらない） */
@media (max-width: 19.99em), (min-width: 375px) and (max-width: 23.4em), (min-width: 768px) and (max-width: 47.99em), (min-width: 1025px) and (max-width: 64em) { .w { white-space: nowrap; } }

/* ===== 大きな文字の形（幅が文字の20倍より狭いとき） ===== */
@media (max-width: 19.99em) {
  :root { --section-py: 56px; --head-gap: 24px; --gutter: 16px; --card-pad: 20px 16px; --sticky-space: calc(2.75rem + 33px); }
  html { scroll-padding-bottom: calc(2.75rem + 25px); }
  body { overflow-wrap: anywhere; }
  .nw { display: inline; }
  .sub-copy br, .body-text br, .cta-text br, .sec-head h2 br { display: none; }
  .sample-band { height: auto; min-height: 28px; flex-wrap: wrap; gap: 4px 0; padding: 4px 12px; line-height: 1.4; text-align: center; }
  .header { height: auto; min-height: 52px; flex-wrap: wrap; padding: 4px 16px; }
  .logo span, .footer-logo span { font-size: calc(.5rem + 12px); letter-spacing: .1em; }
  .header-sub { letter-spacing: .08em; line-height: 1.4; }

  .fv { padding: 0 16px 24px; }
  .fv-hero { display: block; height: auto; }
  .catch-block { writing-mode: horizontal-tb; height: auto; padding-top: 8px; }
  .fv-label { margin: 0 0 8px; padding: 0; letter-spacing: .06em; line-height: 1.5; }
  .fv-label::before { display: none; }
  .catch { font-size: calc(.9375rem + 17px); line-height: 1.4; letter-spacing: 0; }
  .catch em { padding: 0; background: linear-gradient(transparent 60%, var(--color-marker) 60%); }
  .visual { width: auto; height: auto; margin: 8px 0 0; text-align: center; }
  .visual .scene { position: static; width: 200px; margin: 0 auto; }
  .visual .img-note { position: static; margin-top: 4px; line-height: 1.5; }
  .fv-body { margin-top: 16px; }
  .product-name .en { letter-spacing: .08em; }
  .product-name .ja { letter-spacing: .02em; white-space: normal; }

  .offer-head { height: auto; min-height: 32px; padding: 8px 12px; line-height: 1.4; letter-spacing: .02em; }
  .offer-body { padding: 16px 12px; }
  .offer-row { display: block; }
  .offer-price { margin-top: 12px; text-align: left; }
  .offer-price .tax { display: inline-block; margin: 0; white-space: nowrap; }
  .terms { grid-template-columns: 1fr; gap: 4px; }
  .terms li { height: auto; min-height: 40px; justify-content: flex-start; gap: 8px; padding: 6px 12px; font-size: .8125rem; line-height: 1.4; text-align: left; }
  .btn-cta { height: auto; min-height: 60px; padding: 12px 16px; border-radius: 28px; font-size: .9375rem; line-height: 1.4; letter-spacing: .02em; white-space: normal; text-align: center; }
  .btn-cta:focus-visible { border-radius: 28px; }

  .sec-head h2 { font-size: calc(.625rem + 14px); letter-spacing: 0; line-height: 1.5; }
  .cta-title { font-size: calc(.75rem + 16px); letter-spacing: 0; line-height: 1.5; }
  .sec-en { letter-spacing: .12em; }
  .checklist { padding: 4px 12px; }
  .checklist svg { width: 22px; height: 22px; }
  .solution-visual { max-width: 280px; margin: 0 auto 16px; text-align: center; }
  .solution-visual::before { width: 240px; height: 240px; top: 24px; }
  .solution-visual .img-note { position: static; margin-top: 4px; line-height: 1.5; }
  .steps .nw { white-space: nowrap; }
  .timeline::before { display: none; }
  .timeline li { padding-left: 0; }
  .tl-icon { position: static; margin-bottom: 8px; }
  .steps li { grid-template-columns: auto auto 1fr; gap: 8px 12px; }
  .steps li p { grid-column: 1 / -1; }
  .steps li + li::before { display: none; }
  .steps li + li { margin-top: 32px; }
  .step-num { font-size: calc(1.25rem + 20px); }
  .howto-tip { border-radius: 24px; padding: 10px 16px; }

  .offer-product { flex-wrap: wrap; }
  .offer-table, .offer-table tbody, .offer-table tr, .offer-table th, .offer-table td { display: block; width: auto; }
  .offer-table { font-size: .875rem; }
  .offer-table th { padding: 10px 0 0; }
  .offer-table td, .offer-table tr:last-child td { padding: 2px 0 10px; border: 0; }
  .offer-table tr:last-child { border-bottom: 1px solid var(--color-border); }
  .offer-table tr:last-child th { border-bottom: 0; }
  .offer-table .is-returns:last-child th, .offer-table .is-returns:last-child td { padding-left: 10px; padding-right: 10px; }
  .offer-note a { display: inline; padding: 0; margin: 0; }
  .faq summary { padding-right: 28px; gap: 8px; }
  .faq .q, .faq .a-mark { width: auto; }
  .faq .a { gap: 8px; }
  .footer { padding: 40px 16px calc(32px + var(--sticky-space)); }

  /* 下に固定のボタン: 値段の文を外し、ボタン1行だけにする */
  .sticky-info { display: none; }
  .js .sticky-cta { height: auto; padding: 8px 12px calc(8px + env(safe-area-inset-bottom)); }
  .sticky-cta .btn-cta { flex: 1; height: auto; min-height: 2.75rem; padding: 4px 8px; font-size: .875rem; border-radius: 28px; white-space: nowrap; }
}
/* 390px 前後は、見出しをもう少し大きくできる */
@media (max-width: 19.99em) and (min-width: 375px) { .catch { font-size: calc(1.5rem + 8px); } .visual .scene { width: 220px; } }
/* さらに狭いとき（幅が文字の14倍より狭い） */
@media (max-width: 13.99em) {
  .btn-cta .arrow { display: none; }
  .offer-price { white-space: normal; line-height: 1.3; }
  .offer-price .num { font-size: 2.25rem; }
  .fv .visual .scene { width: 160px; }
}
/* 高さが足りないときは、下に固定のボタンを出さない */
@media (max-width: 19.99em) and (max-height: 16.49em), (min-width: 20em) and (max-height: 19.99em) { .js .sticky-cta { display: none; } :root { --sticky-space: 0px; } html { scroll-padding-bottom: 0; } }
/* 広い画面で文字を大きくしたとき（スマホの並びになる）: 見出しと絵が左右に離れないように、中央にまとめる */
@media (min-width: 768px) and (max-width: 47.99em) { .fv-inner { max-width: 26rem; margin: 0 auto; } }
/* 1024px 以上では、文字を大きくしても下に固定のボタンを出さない */
@media (min-width: 1024px) { .js .sticky-cta { display: none; } :root { --sticky-space: 0px; } }
```

### 9-6. 実装の注意
- `.fv-hero`・`.offer-head`・`.terms li`・`.btn-cta` などの固定の高さは、上の CSS が大きな文字の形で `auto` と `min-height` に変える。ほかの幅では `rem` の高さのままで入る
- 表を `display:block` にすると、表として読まれないブラウザがある。`table`・`tbody`・`tr`・`th`・`td` に `role="table"`・`rowgroup`・`row`・`rowheader`・`cell` を付ける
- **404.html**: CSS が中にあるので、同じように `rem` と `em` に変える。帯は「SAMPLE」を折らず、「制作サンプル｜／架空の商品です」で折る。ロゴ・見出し・ボタンは 9-2 と同じ大きさと折り方。写しでは試していないので、320px の200%から確かめる
- 確かめるときは、ブラウザの文字の大きさの設定を変える。`html` の `font-size` を変える方法では、`em` の切りかえが動かない
- 言葉を `<span>` で分けると、文字の位置が最大0.02px ずれ、文字のふちの色がわずかに変わる所がある。**ふつうの大きさの合格は、部品の位置と大きさの差が0.1px 未満で、折れ目が同じこと**

### 9-7. 確かめたこと
写しで、Chrome の文字の大きさの設定を20・24・32px に変えて見た。
- 320・390・430・768・1280px の125・150・200%: 横のはみ出しなし、枠から出る文字なし、`.w` の途中の折れなし
- ふつうの大きさ（320〜1280px の7つの幅）: 部品416個の位置と大きさの差は0.02px まで。折れ目は同じ
- 本文の途中では、「なりませんでし／た。」のような折れが残る（折り返しはブラウザにまかせる）
- まだ: 404、実機、Safari、Firefox、読み上げソフト
