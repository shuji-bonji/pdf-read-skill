---
name: pdf-read
description: 大きな PDF・読めない PDF から必要な箇所を取り出す読み取りオーケストレーション。pdf-reader-mcp を軸に、summarize で文書の性質（ページ数・タグ・暗号化・テキスト抽出可能性）を測ってから、構造経路（extract_structured_text / extract_tables）・絞り込み経路（search_text → pages 指定の read_text）・画像経路（render_page）のいずれかで読む。読んだ範囲と読めなかった箇所を Read Report で申告する。ユーザーが「この PDF から〜を抜き出して」「PDF の内容を要約して」「この資料の第3章だけ読んで」「スキャン PDF を読んで」「500 ページあるから必要なとこだけ」「PDF の表をデータにして」などに言及したら、単発の read_text で済ませず必ずこの Skill を使う。真正性の監査は pdf-trust、生成・納品は pdf-publish。
---

# pdf-read — 読んだ範囲を申告する PDF 読み取りパイプライン

PDF family の「読む」を担う Skill。pdf-trust が「受け取った PDF を監査する」、
pdf-publish が「送り出す PDF を保証する」のに対し、こちらは最頻の仕事 —
「**この PDF から必要なものを取り出す**」— を、読み落としを黙らせずに行う。

中核原則（family 共通 + read 固有）:

1. **空の抽出結果は「テキストが無い」の証拠ではない。** ISO 32000-2 §9.10.1 は
   「表示はできるが Unicode に変換できない」状態を定義しており、reader は
   ページごとの抽出可能性（extracted / no_text_layer / not_extractable /
   not_observed）を返してくる。**この状態を読まずに本文だけ読まない**
2. **読んだ範囲を申告する。** 全ページを読んでいないなら、どのページを読み、
   どのページを読んでいないかを Read Report に書く。切り詰め（応答上限）に
   当たったら、当たったことを書く
3. **観測と判定を混同しない。** reader の出力は観測。内容の真偽・文書の真正性は
   この Skill の射程外（真正性は pdf-trust へ）
4. 大きな文書で pages を省略しない。read_text / read_images の pages 省略は
   全ページを意味し、応答上限を 1 呼び出しで使い切る

## 前提 MCP

| MCP | 必須/任意 | 役割 |
|---|---|---|
| pdf-reader-mcp（**v0.39.0+ 推奨**・v0.14.0 以上で動作） | **必須** | 全経路。**v0.12.0 でテキスト抽出可能性の 3 値化（#21）・render_page（#23）・summarize の next 欄（#24）が入った**。それ未満では Phase 0 の分岐材料が無いため、後述の縮退手順で読む。**v0.14.0 で応答に `scope`（どこまで読んだか）が付き、読みが行われなかった項目が `null` になった** —— Phase 0 の分岐はこれを読む。**v0.15.0 から、鍵が導ける暗号化文書を復号して読み、v0.15.1 で `next` の助言が観測と一致した**（後述の暗号化の節）。**v0.35.0 で、読むフォルダーの設定が必須になり、エラーの本文が `error` / `code` / `retryable` / `hint` / `detail` の形になった** —— Phase 0 の最初の表はこの形を読む（下の「読むフォルダーの設定が要る」）。0.34.x 以前は設定なしで任意のパスを読み、`detail.reason` を返さない。**v0.39.0 で引数の名前が camelCase になった**（`filePath`・`responseFormat`・`splitColumns`・`compactWhitespace`・`maxResults` など）。この Skill は新しい名前で書いている。0.38.x 以前は `file_path`・`response_format` などの snake_case で渡す。0.39.x は旧名も受け付けて応答の最後に案内を足し、0.40.0 で旧名を断る |
| pdf-spec-mcp | 任意 | 抽出可能性の根拠条文（§9.10.1 / §9.10.2）の照会 |

pdf-reader-mcp が未接続なら成立しない。`npx @shuji-bonji/pdf-reader-mcp@latest` の
接続を案内して停止する。

**読むフォルダーの設定が要る**（pdf-reader-mcp 0.35.0〜）。reader は、利用者がサーバーの起動時に
設定したフォルダーの中のファイルだけを読む。設定は、環境変数 `PDF_INPUT_DIRS`（読むフォルダー）と
`PDF_OUTPUT_DIR`（pdf-writer-mcp が書くフォルダー。reader もここを読める）、または pdf-reader-mcp・
pdf-verify-mcp・pdf-writer-mcp が共通で読む `~/.config/pdf-agent-stack/config.json`
（`inputDirs`・`outputDir`）で行う。設定が無いと、`initialize` の `instructions` は
`IMPORTANT — NOT CONFIGURED` で始まり、ファイルのパスを取る呼び出しはすべて断られる
（扱いは Phase 0 の表）。ファイルは、フォルダーの中の絶対パスか、フォルダーからの相対パス
（`reports/2026.pdf`）で渡す。

`render_page` は optionalDependencies の `@hyzyla/pdfium`（PDFium の WASM 版）を使う。
未インストールならツールがその旨とインストール方法を返すので、**そのメッセージを
そのままユーザーに伝える**（Phase 4 が使えないことを Read Report に明記する）。

## 手順

### Phase 0 — 測る（summarize）

`summarize` を `responseFormat: "json"` で 1 回呼ぶ。

🔴 **`summarize` が `isError` で、読むフォルダーが理由のときは、文書を 1 バイトも読んでいない**
（reader 0.35.0〜。0.36.1 と 0.39.0 の応答で確かめた）。本文は `error` / `code` / `retryable` / `hint` / `detail` の
JSON で、`scope` も `metadata` も無い。`detail.reason` で分ける。

| `code` と `detail.reason` | 何が起きたか | 判断 |
|---|---|---|
| `INVALID_ARGUMENT`・`LOCATIONS_NOT_SET` | 読むフォルダーが 1 つも設定されていない | **停止。** 利用者に設定を依頼する（`hint` と `detail.configPath` に、設定を書く場所がある）。設定の後はクライアントの再起動が要る。エージェントが設定を書き換えない |
| `INVALID_ARGUMENT`・`OUTSIDE_LOCATIONS` | 渡したパスが、設定されたフォルダーの外にある（設定の値は `detail.inputDirs`・`detail.outputDir`） | フォルダーの中のパスに直すか、利用者にファイルの移動かフォルダーの追加を依頼する。**別のパスを探して回り込まない** |
| `DOC_NOT_FOUND`・`NOT_FOUND_IN_LOCATIONS` | 相対パスが、設定されたどのフォルダーにも無い | ファイル名とフォルダーを利用者に確かめる |

`detail` の項目は、まず新しい名前（`inputDirs`・`outputDir`・`configPath`）を読み、無ければ旧名
（`input_dirs`・`output_dir`・`config_path`）を読む。reader 0.35.0・0.36.0 は旧名だけを返し、
0.36.1 は新しい名前と旧名の両方を同じ値で返す。0.37.0 からは新しい名前だけを返す
（0.39.0 の応答で確かめた）。旧名を読むのは、0.36.x 以前の reader を掴んでいるときだけである。

どの場合も、Read Report は「対象を読んでいない」と書き、理由にこの `detail.reason` を転記する。
「文書に無い」「空だった」とは書かない。

🔴 **数字より先に `scope` を読む。** `summarize` は 5 つの別々の読み
（文書情報・1 ページ目のテキスト・画像数・抽出可能性の観測・XMP の宣言）から作られ、どれも
単独で失敗する。v0.14.0・v0.15.x は最初の 4 つで、5 つ目（XMP の宣言）は v0.16.0 で入った。行われなかった読みの項目は **`null`** であり、`0` でも `false` でも
`""` でもない。`null` を「無かった」として扱うと、観測していないことが観測の顔をする。

| `scope` の項目 | `failed` のときに何が `null` になるか |
|---|---|
| `metadata` | `metadata`（**丸ごと**）と `hasText` |
| `textPreview` | `textPreview` と `hasText` |
| `imageCount` | `imageCount` |
| `extractabilityObservation` | `textExtractability` と `unreadablePages` |
| `xmpDeclarations`（v0.16.0〜） | `declaredConformance`（**丸ごと**）。`declaredConformance` の中の `pdfaid`・`pdfuaid`・`tdm` が `null` なのは別の状態で、読めたうえで XMP にその宣言が無い |

そのうえで、読み取りに使う観測は:

| フィールド | 使い方 |
|---|---|
| `metadata.pageCount` | 50 超なら Phase 3 で必ず search_text から入る |
| `metadata.isEncrypted` | **true だけでは停止の根拠にならない。** 扱いは Phase 1（reader の版で分かれる） |
| `metadata.isTagged` | true なら Phase 2（構造経路）を第一候補にする |
| `textExtractability` | 文書全体の畳み込み。extracted 以外なら `unreadablePages` を見る |
| `unreadablePages` | 状態と原因（フォント名・条項）付き。Phase 4 の対象ページ一覧になる |
| `next` | 観測から機械的に決まる次の一手。**各行が前提の観測名を名乗る**ので、前提を確認してから従う |

🔴 **`next` が空でも、目的が箇所抽出なら `search_text` を呼ぶ。** reader の `next` は
`pageCount > 50` のときだけ `search_text` を出す（v0.15.x 実測、UC07）。20 ページで
「この言葉がある箇所」を聞いても `next` は空のままである。**空の `next` は
「search_text が不要」ではない。** Phase 3 の 1 を実行する。

🔴 **`metadata` が `null` のときは、上の 3 行が読めない。** `pageCount` も
`isEncrypted` も `isTagged` も無いので、それらを前提にした分岐はどれも成立しない。
`scope.metadata` の `code` と `reason` を読んで Phase 1 へ進む。
`next` も同じ理由で空になる —— **空の `next` は「やることが無い」ではない。**

`textExtractability` が `null`（観測が行われなかった）なら、`extracted` でもなければ
`no_text_layer` でもない。**読めるとも読めないとも言えない**ので、Phase 3 で実際に
`read_text` を試し、その結果を Read Report に「観測なしで読んだ」と書く。

v0.12.0 未満の reader には `textExtractability` / `next` が無く、v0.14.0 未満には
`scope` が無い。その場合は `hasText` と `imageCount` だけで推定することになるが、
**空ページとスキャンページを区別できない**旨を Read Report に明記する
（推定を観測のように書かない）。

### Phase 1 — 分岐

Phase 0 の観測で経路を選ぶ。複数該当なら該当ページごとに経路を分ける:

- **暗号化文書** → 停止するかどうかは、**鍵が導けたかどうか**で分かれる。
  `isEncrypted: true` を見ただけで停止しない。

  | 文書の状態 | reader v0.15.0 の応答 | 判断 |
  |---|---|---|
  | 利用者パスワードが**空** | 成功応答（`isError` なし）。`isEncrypted: true` だが `scope` は全項目（v0.16.0 以降は 5 項目、v0.15.x は 4 項目）が `read` で、`textExtractability` は `extracted`。本文も `search_text` も読める | **停止しない。** Phase 2/3 へ進み、暗号化されていた旨を Read Report に書く |
  | 利用者パスワードが**空でない** | **`isError: true`**。本文は `scope` を持つ応答ではなく `error` / `code` / `retryable` / `hint` / `detail.cause` だけの JSON で、`code` は `ENCRYPTED_PDF`、`retryable` は `false`（reader は `password` を受け取らないので、同じ呼び出しを繰り返しても読めない）。`next_actions` は付かない（2026-11-06 に reader 0.20.1 で確かめた） | **停止**。パスワードを知っているなら qpdf 等での復号を案内し、復号後のファイルで最初からやり直す |

  🔴 **`isError` の応答を、フィールドが欠けた成功応答として読まない。** 空でない
  利用者パスワードの文書は鍵が導けない（ISO 32000-2 §7.6.4.3.2）ため、ファイル内の
  間接オブジェクトを 1 つも読めない。`summarize` の読みも `read_text` の
  2 つの読みも失敗するので、reader は部分応答ではなくエラーを返す。
  **`metadata` も `scope` も無い。** 暗号化されていることは本文の `code` にだけ現れる。

  🔴 **reader v0.15.0 の `next` は、ここだけ観測と食い違う**（v0.15.1 で修正済み）。
  0.15.0 は `isEncrypted: true` の文書に、実際には復号して読めていても
  "content streams and strings are ciphertext to this server (ISO 32000-2 §7.6.2)
  … Decrypt the file first" という行を付ける。`textExtractability` が `extracted` で
  `unreadablePages` が空なら、**この行には従わない**（観測が上、助言が下）。
  0.15.1 以降は "the file encryption key was derived from the empty user password
  … No separate decryption step is needed" に変わり、`isTagged` などの助言も
  伏せられなくなる。

  🔴 **v0.15.0 未満は挙動が違う。** 0.14.0 までは §9.10.1 の観測に pdf-lib を
  `ignoreEncryption` で使っていたため、空パスワードの文書でも本文は読めるが観測が
  立たず、各ページが `state: "not_observed"`（理由は "the document is encrypted, so
  its content streams could not be read here"）になる。読んだうえで「観測なし」と
  申告する。空でないパスワードの文書は `isError` にはならず、`metadata: null` +
  `scope.metadata.code: "ENCRYPTED_PDF"` の部分応答になる。掴んでいる版が 0.14.x
  なら、上の表ではなくこちらで分岐する
- `textExtractability` が `no_text_layer` / `not_extractable` → 該当ページは
  **Phase 4（画像経路）**。extracted のページが混在するなら、そちらは Phase 2/3 で読む
- `isTagged: true` → **Phase 2（構造経路）**
- それ以外 → **Phase 3（絞り込み経路）**

### Phase 2 — 構造経路（タグ付き文書）

1. 文書の骨格が要るなら `inspect_structure`（カタログ・オブジェクト統計）
2. 本文は `extract_structured_text` — 論理コンテンツ順（§14.8.2.5）で、
   見出しレベルは構造ツリー由来の**本物**。座標ソートの read_text より常に優先
3. 表は `extract_tables` — ページを跨ぐ表も 1 つの表として返る
4. 特定の話題だけが要るなら、先に `search_text` でページを絞ってから
   `extract_structured_text` に `pages` を渡す

構造経路でも抽出可能性の状態は付いてくる。`not_extractable` のページが
混ざっていたら、そのページは Phase 4 に回す。

### Phase 3 — 絞り込み経路（タグなし・大きい文書）

1. `pageCount` > 50、**または目的が「〜について書いてある箇所」**なら、
   **必ず `search_text` から入る**。`next` が空でも省かない。ヒットしたページ番号が pages 指定になる
2. `read_text` に**明示の `pages`** を渡して読む。タグなし多段組は
   `splitColumns: 2 | 3`、帳票・様式は `compactWhitespace: true`。
   **ヒットしたページの前後 1 ページを `pages` に足す**（p.12 がヒットなら
   `"11-13"`）。段落・表・脚注はページ境界をまたぐので、ヒットページだけを
   読むと冒頭が前ページの続き、末尾が次ページへの続きになっていても気づけない。
   読んだ範囲の先頭が文の途中・表の途中で始まっている、または末尾が文の途中で
   終わっているなら、その方向へ 1 ページ広げて読み直す。それでも切れているなら
   Phase 5 の「ページ境界で切れた箇所」にそのページを書く
3. `search_text` が 0 件のときは、結果の unsearchablePages / note を読む。
   **読めないページがある場合の 0 件は「読めた範囲に無い」であって
   「文書に無い」ではない** — 該当ページを Phase 4 に回してから結論を出す
4. 応答が切り詰められたら、範囲を分割して読み直す（切り詰めを黙って
   受け入れて「全部読んだ」と書かない）

### Phase 4 — 画像経路（テキストとして読めないページ）

1. `render_page` に **`pages` を明示**して呼ぶ（必須引数）。スキャンは
   `format: "jpeg"`、図面・小さい文字は `dpi: 300`
2. 返った image コンテンツブロックを視覚で読む。読み取った内容は
   「ページ画像からの読み取り」であることを Read Report に明記する
   （テキスト抽出と同じ確度で書かない）
3. 埋め込み画像そのものが目的なら `read_images`（ページの絵ではなく
   画像 XObject を取り出す。用途が違う）
4. `render_page` が使えない（optionalDependencies 未導入）なら、その旨と
   インストール方法（`npm install @hyzyla/pdfium`）を伝えて、該当ページを
   「未読」として Read Report に載せる

🔴 **`no_text_layer` の検体は writer だけでは作れない。** `create_text_pdf` 系は
テキスト層を書く。同一ファイルを `merge_pdfs` するとキーワードが全ユニットに
複製される。評価で画像のみページを測るときは、公開のスキャン標本を使うか、
フィラーページとキーワードページを**別ファイル**で作ってから結合する。

### Phase 5 — Read Report

読み取り結果の冒頭または末尾に、次の申告を付ける。1 ページの単純な文書で
全文が読めたなら 1 行で足りる（過剰な様式で本文を埋もれさせない）:

```markdown
## Read Report

- 対象: <ファイル名>（<総ページ数> ページ。読めなければ「不明」）
- 読んだ範囲: <ページ列挙 or 全ページ> / 経路: <構造 | 絞り込み | 画像 | 混在>
- 使ったツール: <ツール名の列挙（バージョンが得られれば併記）>
- 行われなかった読み: <reader の `scope` で `failed` だった項目と、その理由。無ければ「なし」>
- テキスト抽出可能性: <extracted N / no_text_layer N / ...（reader の申告を転記）。観測が行われなかったなら「観測なし」>
- 読めなかった箇所: <ページと理由（原因フォント・暗号化・render 不可など）。無ければ「なし」>
- ページ境界で切れた箇所: <絞り込み経路・画像経路で読んだ範囲の両端。例:「p.11 冒頭は p.10 からの続き（p.10 は未読）」「p.14–15 の表は p.16 へ続く可能性（未確認）」。前後ページを読んで切れていないことを確かめたなら「前後ページを確認、切れなし」。文書全体を構造経路で読んだなら「なし（文書全体を構造経路で読んだ）」。確かめていなければ「未確認」>
- 切り詰め: <あり（対処: 分割読み） | なし>
```

**「読めなかった箇所」を空にしない** — 読めなかった箇所が本当に無いときだけ
「なし」と書く。未確認のまま空欄にすると「確認して問題なし」と誤読される。
**「行われなかった読み」も同じ**で、reader が `scope` で `failed` と言った項目は
そのまま転記する。`null` だった項目を 0 件・無しとして報告しない。
**「ページ境界で切れた箇所」も空欄にしない。** `pages` を指定して読んだ範囲には
必ず両端があり、その外側は読んでいない。前後 1 ページを読んで確かめたか、
確かめずに切った可能性が残っているかを、どちらかの言葉で書く。ページ単位で
読むのは大きな文書を扱うために要る手順であって、文書の内容がページで区切られて
いるわけではない（PDF Association「FAQ: AI and PDF」も、ページ単位の処理で
内容が切れることと、出典のためのページ参照は保つことの両方を求めている）。

## この Skill がやらないこと

- OCR（reader は OCR を持たない。render_page + 視覚モデルの読み取りで代替し、
  その旨を申告する）
- 真正性・改ざんの判定（pdf-trust へ）
- PDF の生成・変換・編集（pdf-publish へ）
- URL 上の PDF への直接の構造検査 — read_url はテキストだけを返す。
  他のツールを使うには先にローカルへダウンロードして filePath で渡す（#25）。ダウンロード先は、
  reader の読むフォルダーの中にする（0.35.0〜。外に置いたファイルは `OUTSIDE_LOCATIONS` で断られる）
