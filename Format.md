[[Home]] > [[TrueType 形式|Format]]

# TrueType 形式

TrueType フォント (.ttf) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_TTF で読みたい人は「レベル 3」から読んでください。
IO_TTF が読むのは、ファイル先頭のオフセットテーブルとテーブルディレクトリだけです。各表の中身は、このページで形を説明しますが、IO_TTF は解釈しません。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | フォントを使ったことがある人 | TrueType とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | オフセットテーブルとテーブルディレクトリ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | フィールド、チェックサム、主な表 (head、cmap、loca、glyf) |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、OpenType・TTC・WOFF、落とし穴、安全、道具 |

例に使う `sample.ttf` は、FontForge で作った 1500 バイトのフォントです。グリフは 4 個 (.notdef と空のグリフ 3 個。そのうち 1 つが A) で、表は 13 個あります。

# レベル 1: 入門

## TrueType とは

TrueType は、文字の形を輪郭 (アウトライン) で持つフォントの形式です。Apple が作り、1991 年の Mac (System 7) で使われ始め、1992 年の Windows 3.1 にも入りました。
後に Microsoft と Adobe がこれを広げて OpenType にし、OpenType は ISO/IEC 14496-22 (Open Font Format) として規格になっています。いまの `.ttf` `.otf` はどちらも OpenType の仕様で読めます。

| ファイル | 中身 |
|---|---|
| `.ttf` | TrueType の輪郭 (glyf 表) を持つフォント |
| `.otf` | 多くは CFF の輪郭を持つフォント。TrueType の輪郭のこともある |
| `.ttc` `.otc` | 複数のフォントを 1 つにまとめたもの (コレクション) |
| `.woff` `.woff2` | Web 用に、上の形式を圧縮して包んだもの |

## 全体の形

TrueType フォントは「表 (テーブル)」の集まりです。文字の形、文字コードとの対応、名前、行の高さなどが、それぞれ別の表に入っています。
ファイルの先頭に目次 (テーブルディレクトリ) があり、各表の名前 (4 文字のタグ)、位置、長さが並びます。

![TrueType フォントの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-overview.svg)

1. **オフセットテーブル** (12 バイト): 形式の種類と、表の数。
2. **テーブルディレクトリ** (16 バイト × 表の数): 表ごとのタグ、チェックサム、位置、長さ。
3. **表の実体**: ディレクトリが指す位置に、それぞれの表が置かれます。

この「表の目次 + 表」の入れ物を sfnt と呼びます。

# レベル 2: 基礎

## 表はタグで見分ける

表の名前は 4 バイトの ASCII 文字 (タグ) です。4 文字に満たない名前は空白で埋めます (`cvt ` は `cvt` の後に空白 1 つ)。大文字と小文字は区別します。

どのフォントにも必要な表は次の 8 つです。

| タグ | 内容 |
|---|---|
| `cmap` | 文字コードからグリフ番号への対応 |
| `head` | フォント全体の情報 (単位、日時、外接矩形など) |
| `hhea` | 横書きの行の情報 (アセント、ディセントなど) |
| `hmtx` | グリフごとの送り幅と左の余白 |
| `maxp` | グリフ数と、処理に必要な最大値 |
| `name` | フォント名、著作権表示などの文字列 |
| `OS/2` | Windows 向けの寸法や分類 |
| `post` | PostScript 向けの情報とグリフ名 |

TrueType の輪郭を持つフォントには、さらに `glyf` (輪郭) と `loca` (各グリフの `glyf` の中の位置) があります。`cvt ` `fpgm` `prep` `gasp` はヒンティング (小さい文字をきれいに出す命令) 用で、無くても構いません。

## 数はビッグエンディアン

2 バイトや 4 バイトの数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 00 05 c0` は 0x000005C0 = 1472 です。

## 実際のバイト列

`sample.ttf` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 0001 0000 000d 0080 0003 0050 4646 544d  ...........PFFTM
00000010: b36e 79d4 0000 05c0 0000 001c 4f53 2f32  .ny.........OS/2
00000020: 55bc 5fa5 0000 0158 0000 0060 636d 6170  U._....X...`cmap
00000030: 000f 03ef 0000 01c8 0000 0142 6376 7420  ...........Bcvt
```

- 0 バイト目の `00 01 00 00` は、TrueType の輪郭を持つフォントであることを表します。
- 4 バイト目の `00 0d` が表の数 (13) です。
- 12 バイト目から、16 バイトずつのテーブルレコードが 13 個続きます。最初は `FFTM` (FontForge が付ける表) で、位置 0x5c0 = 1472、長さ 0x1c = 28 です。

## IO_TTF で見る

`sample/ttfdump.php` は、テーブルディレクトリを 1 行に 1 つずつ、ファイルに書かれた順 (仕様どおりのフォントならタグの昇順) で出します。数は 10 進です。

```
% php sample/ttfdump.php -f sample.ttf
tag:FFTM checkSum:3010361812 offset:1472 length:28
tag:OS/2 checkSum:1438408613 offset:344 length:96
tag:cmap checkSum:984047 offset:456 length:322
tag:cvt  checkSum:2163321 offset:780 length:4
tag:gasp checkSum:4294901763 offset:1464 length:8
tag:glyf checkSum:1034262078 offset:796 length:84
tag:head checkSum:784991743 offset:220 length:54
tag:hhea checkSum:69141085 offset:276 length:36
tag:hmtx checkSum:117964833 offset:440 length:16
tag:loca checkSum:5505108 offset:784 length:10
tag:maxp checkSum:4718649 offset:312 length:32
tag:name checkSum:2991341673 offset:880 length:540
tag:post checkSum:4292870197 offset:1420 length:42
```

PHP からは `_table` の配列で読めます ([README](https://github.com/yoya/IO_TTF#usage) の例)。

```php
$ttf = new IO_TTF();
$ttf->parse(file_get_contents('sample.ttf'));
print_r($ttf->_table[6]);   // Array ( [tag] => head [checkSum] => 784991743 [offset] => 220 [length] => 54 )
```

# レベル 3: 詳細

## オフセットテーブルとテーブルレコード

![オフセットテーブルとテーブルレコードのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-header.svg)

オフセットテーブル (ファイルの位置 0、12 バイト):

| 位置 | 大きさ | 内容 | IO_TTF |
|---|---|---|---|
| 0 | 4 | sfntVersion (下の表) | `_offsetTable['sfntVersion']` に 4 バイトのまま入れる (`_scalerType` には値でなく `true` が入る) |
| 4 | 2 | numTables: 表の数 | ループの回数に使い、`_offsetTable['numTables']` にも入れる |
| 6 | 2 | searchRange: 16 × (numTables 以下で最大の 2 のべき) | `_offsetTable` に入れるだけ (確かめない) |
| 8 | 2 | entrySelector: log2(searchRange / 16) | 同上 |
| 10 | 2 | rangeShift: numTables × 16 − searchRange | 同上 |

テーブルレコード (位置 12 から 16 バイトずつ、numTables 個):

| 位置 | 大きさ | 内容 | IO_TTF のキー |
|---|---|---|---|
| 0 | 4 | タグ | `tag` |
| 4 | 4 | 表のチェックサム | `checkSum` |
| 8 | 4 | 表の位置 (ファイルの先頭から) | `offset` |
| 12 | 4 | 表の長さ (4 バイト境界へのパディングを含まない) | `length` |

sfntVersion の値:

| 値 | 意味 |
|---|---|
| `00 01 00 00` | TrueType の輪郭 (glyf 表) |
| `4F 54 54 4F` (`OTTO`) | CFF の輪郭 (CFF 表、CFF2 表) |
| `74 72 75 65` (`true`) | Apple の仕様で認められた値 (古い Mac 用)。OpenType では使わない |
| `74 79 70 31` (`typ1`) | Apple の仕様で認められた値。OpenType では使わない |

決まりごと:

- テーブルレコードはタグの昇順に並べます。バイト値で比べるので、大文字のタグ (`FFTM` `OS/2`) が小文字のタグより先に来ます。
- 表の実体は 4 バイト境界から始め、すき間は 0 で埋めます。並び順は決まっていません (`sample.ttf` では `head` が最初)。
- 同じタグの表は 1 つまでです。

## テーブルの種類と参照関係

sfnt のテーブルは 4 文字タグで区別され、テーブルディレクトリが各テーブルの位置と長さを示します。フォント種別により必須表・任意表は異なります。以下は TrueType アウトラインと OpenType で重要な標準表を、何を持つかで分類したものです。タグ末尾の空白も識別子の一部です。

| 情報の種類 | 主なテーブル | 内容と依存関係 |
|---|---|---|
| フォント全体 | head, maxp | head は座標系、全体の境界、loca 形式など。maxp はグリフ数と TrueType 命令実行資源の上限 |
| 文字コード対応 | cmap | Unicode 等の文字コードから glyph ID への対応。1 文字が複数の cmap subtable に現れることがある |
| グリフ形状 | loca, glyf | loca は glyph ID ごとの glyf 内オフセット、glyf は輪郭点・輪郭終端・複合グリフ参照を格納。glyph ID 順に対応 |
| メトリクス | hhea, hmtx | 水平ベースライン情報と glyph advance width/left side bearing。最後の幅を複数 glyph が共有する圧縮配置がある |
| 垂直メトリクス | vhea, vmtx | 縦書き用の advance height/top side bearing。存在しないフォントもある |
| 命名・互換 | name, OS/2, post | name はファミリ名など、OS/2 は重量・幅・文字範囲・メトリクス等、post は PostScript 名や斜体など |
| TrueType hinting | cvt , fpgm, prep, gasp | control value、フォント関数、サイズごとの準備処理、グリッドフィッティング動作を定義する補助表 |
| OpenType レイアウト | GSUB, GPOS, GDEF, BASE, JSTF | 字形置換、位置調整、グリフ分類、基線、ジャスティフィケーション等。合字やカーニングは cmap/glyf だけでは完結しない |
| CFF アウトライン | CFF  (4 文字タグ CFF + 末尾空白) または CFF2 | OTTO sfntVersion で使われる輪郭形式。TrueType の loca/glyf と異なる表現 |
| 可変フォント | fvar, avar, gvar, HVAR, MVAR, STAT | 軸・インスタンス、軸座標変換、グリフ形状差分、メトリクス差分、軸の表示名を定義 |
| カラーグリフ | COLR/CPAL, CBDT/CBLC, sbix, SVG  (末尾空白付きの 4 文字タグ) | グリフを色レイヤー、ビットマップ、SVG 等で表す拡張群。基本の glyf だけでは描画情報を表しきれない |

文字表示では cmap が glyph ID を決め、アウトライン表とメトリクス表が形と送り幅を供給し、GSUB/GPOS が文脈に応じた置換・位置調整を加えます。フォントのタグ一覧は実装拡張でも増えるため、この表は標準テーブルの主要群を示すもので、未知タグを不正とみなす一覧ではありません。

IO_TTF のテーブルディレクトリの取得項目は [[機能|API]] を参照。

## チェックサム

表のチェックサムは、表を 4 バイトずつのビッグエンディアンの数として足し合わせ、下位 32 ビットを取ったものです。長さが 4 の倍数でなければ、0 で埋めたものとして計算します。

`head` 表だけは特別です。`head` には checksumAdjustment というフィールドがあり、次の手順で決めます。

1. checksumAdjustment を 0 にする。
2. すべての表のチェックサムを計算し、テーブルレコードに入れる。
3. ファイル全体のチェックサムを計算する。
4. 0xB1B0AFBA からそれを引いた値を checksumAdjustment に入れる。

`head` のチェックサムを確かめるときは、checksumAdjustment を 0 とみなして計算します。`sample.ttf` で計算すると、13 個の表のチェックサムはすべてレコードの値と合い、checksumAdjustment は 0x2D05C6E6 で手順どおりの値でした。IO_TTF はチェックサムを読むだけで、確かめません。

## head 表

フォント全体の情報です。大きさは 54 バイトです。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 2 + 2 | 版 (1.0) |
| 4 | 4 | fontRevision: フォントの版 (16.16 の固定小数点) |
| 8 | 4 | checksumAdjustment (上) |
| 12 | 4 | magicNumber: `5F 0F 3C F5` |
| 16 | 2 | flags |
| 18 | 2 | unitsPerEm: 1 em の座標の単位数 (16〜16384。TrueType では 2 のべきを勧める) |
| 20 | 8 | created: 作成日時 (1904-01-01 00:00 UTC からの秒) |
| 28 | 8 | modified: 更新日時 (同じ) |
| 36 | 2 × 4 | xMin, yMin, xMax, yMax: 全グリフの外接矩形 |
| 44 | 2 | macStyle (ビット 0 が太字、1 が斜体) |
| 46 | 2 | lowestRecPPEM: 読める最小のピクセル数 |
| 48 | 2 | fontDirectionHint (廃止。2 を入れる) |
| 50 | 2 | indexToLocFormat: `loca` の形式 (0 は 2 バイト、1 は 4 バイト) |
| 52 | 2 | glyphDataFormat (0) |

`sample.ttf` の `head` (位置 220) です。

```
000000dc: 0001 0000 0001 0000 2d05 c6e6 5f0f 3cf5  ........-..._.<.
000000ec: 000b 03e8 0000 0000 e730 6140 0000 0000  .........0a@....
000000fc: e730 6140 0021 0000 012a 029a 0000 0008  .0a@.!...*......
0000010c: 0002 0000 0000                           ......
```

unitsPerEm は 0x03e8 = 1000、created は 0xe7306140 秒で 2026-11-28 10:45:20 UTC、indexToLocFormat は 0 です。

## 文字から形を引く (cmap、loca、glyf)

![文字から形を引く流れ](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-glyph-lookup.svg)

- cmap: 文字コードからグリフ番号への対応です。中に、環境 (プラットフォーム ID とエンコーディング ID) ごとの対応表 (サブテーブル) が並びます。Unicode の BMP には形式 4 (区間ごとに差分を持つ) が、BMP の外の文字には形式 12 がよく使われます。`sample.ttf` には (0, 3)、(1, 0)、(3, 1) の 3 つがあります。
- loca: グリフ番号から `glyf` の中の位置への対応です。グリフ数 + 1 個の数が並び、グリフ n の大きさは loca[n+1] − loca[n] です。0 なら形がありません (空白など)。`head` の indexToLocFormat が 0 なら 2 バイトずつで、値を 2 倍したものが位置です。
- glyf: グリフごとの輪郭です。先頭に輪郭の数と外接矩形があり、その後に点の座標とヒンティングの命令が続きます。輪郭の数が負のものは、ほかのグリフを組み合わせた複合グリフです。
- グリフの数は `maxp` の numGlyphs にあります。グリフ 0 は、フォントに無い文字の代わりに出す「.notdef」と決まっています。

# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 4 バイトで種類を見分けます (TrueType、`OTTO`、`ttcf`、`wOFF`、`wOF2`)。
2. オフセットテーブルの numTables だけを信じ、searchRange などは numTables から計算し直します (仕様もそう勧めています)。
3. テーブルレコードの位置と長さが、ファイルの中に収まっているか確かめてから、表を読みます。
4. 表を読むときは、まず版を見ます。知らないメジャー版の表は、無いものとして扱います。
5. 必要なら、チェックサムを確かめます (`head` は checksumAdjustment を 0 とみなす)。

IO_TTF はテーブルディレクトリを読むところまでで、1〜5 の確認はしません (下の「IO_TTF でどこまで読めるか」)。

## 版や拡張の違い

| 形式 | 見分け方 | 違い |
|---|---|---|
| TrueType の輪郭 | sfntVersion `00 01 00 00` | `glyf` と `loca` に形がある |
| CFF の輪郭 (.otf) | sfntVersion `OTTO` | `CFF ` か `CFF2` に形があり、`glyf` `loca` が無い |
| コレクション (.ttc .otc) | 先頭が `ttcf` | 先頭にフォントの数と、各フォントのテーブルディレクトリの位置が並ぶ。表は複数のフォントで共有できる。位置はすべてファイルの先頭から |
| WOFF / WOFF2 | 先頭が `wOFF` / `wOF2` | 各表を圧縮して包んだもの。展開すると sfnt に戻る |
| 可変フォント | `fvar` 表がある | 太さなどを連続して変えられる。`gvar` などに差分を持つ |
| カラーフォント | `COLR` `CPAL` `CBDT` `sbix` `SVG ` などがある | 色の付いた形 (絵文字など) を持つ |

## よくある落とし穴・互換性

- タグの空白: `cvt ` のように、空白を含めて 4 バイトで比べます。
- length はパディングを含まない: 次の表の位置は `offset + length` ではなく、4 バイト境界に切り上げた位置です。
- オフセットの起点: テーブルレコードの offset はファイルの先頭から、表の中のサブテーブルへのオフセットはたいてい表の先頭から数えます。コレクションでは、テーブルディレクトリの位置も表の位置もファイルの先頭からです。
- 日時は 1904 年から: UNIX 時刻 (1970 年から) との差は 2082844800 秒です。
- 名前の文字コード: `name` 表の文字列は、Windows 用 (プラットフォーム 3) なら UTF-16BE、Mac 用 (プラットフォーム 1) なら Mac の文字コードです。

## 安全

フォントは、ブラウザや OS がそのまま読み込むので、攻撃に使われてきました。Windows のカーネルの TrueType 処理の脆弱性 (CVE-2011-3402) は、Duqu というマルウェアに使われています。

- テーブルレコードの位置と長さ、表の中の位置と数を、すべてファイルの大きさと照らして確かめます。
- `loca` の値が増えていく順になっているか、`glyf` の外を指していないかを確かめます。
- 複合グリフはほかのグリフを参照するので、参照の輪 (自分自身を含む) と深さに上限を設けます。
- ヒンティングの命令は小さな仮想機械で実行されるので、命令の数と実行の回数に上限を設けます。
- 信頼できないフォントは、OpenType Sanitizer (OTS) のような検査を通してから使う方法があります (ブラウザが Web フォントに使っています)。

## 道具

| 道具 | 使い方 |
|---|---|
| `ttx -l font.ttf` | 表の一覧 (fontTools) |
| `ttx -t head font.ttf` | 指定した表を XML にして中身を見る (fontTools) |
| `fontforge` | フォントを開いて編集、別の形式で書き出す |
| `xxd font.ttf` | バイト列をそのまま見る |
| `php sample/ttfdump.php -f font.ttf -h` | IO_TTF でテーブルディレクトリを出す (`-h` で 16 進ダンプ付き) |

## IO_TTF でどこまで読めるか

- 解釈するのはテーブルディレクトリ (タグ、チェックサム、位置、長さ) だけで、各表の中身は解釈しません。`build()` は表の中身をバイト列のまま書き戻し、位置と長さだけを計算し直します。
- sfntVersion を確かめないので、`.otf` (`OTTO`) のテーブルディレクトリも読めます。一方、`ttcf` (コレクション) や WOFF を渡すと、エラーにならずに意味の無い値を返すことがあります (WOFF で試すと、表が 1 個の誤った結果になりました)。
- チェックサムは確かめません。

詳しくは [README の「既知の制限」](https://github.com/yoya/IO_TTF#既知の制限) にあります。

## 輪郭が 0 バイトでも送り幅は 500

tests/data の `minimal.ttf` は `maxp.numGlyphs` が 1 です。短形式の `loca` は `00 00 00 00` の 4 バイトで、先頭と番兵 (最後の 1 個) の両方が `glyf` の位置 0 を指します。したがってグリフ 0 の輪郭の長さは `2 × (0 − 0) = 0` です。一方、`hmtx` の先頭は `01 F4 00 00` で、送り幅は 500 フォント単位、左サイドベアリングは 0 です。描く点が一つもなくても、組版ではペンが 500 単位進みます。

短形式の `loca` は 16 ビットの値を 2 倍して使うので、偶数のオフセットしか表せず、最大は `0xFFFF × 2 = 131070` バイトです ([OpenType の loca 仕様](https://learn.microsoft.com/en-us/typography/opentype/spec/loca))。


```mermaid
flowchart TD
A["glyph ID 0"] --> B["loca の 2 項目はともに 0"]
B --> C["glyf の占有長 0"]
A --> D["hmtx の advanceWidth は 500"]
C --> E["何も描かず 500 単位進む"]
D --> E
```

[テストデータ生成コード](https://github.com/yoya/IO_TTF/blob/main/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_TTF/blob/main/tests/run.php)

## 仕様

- [OpenType specification](https://learn.microsoft.com/en-us/typography/opentype/spec/) (Microsoft。sfnt の構造は [OpenType font file](https://learn.microsoft.com/en-us/typography/opentype/spec/otff)、各表は同じところにある)
- [TrueType Reference Manual](https://developer.apple.com/fonts/TrueType-Reference-Manual/) (Apple)
- ISO/IEC 14496-22 (Open Font Format。OpenType と同じ内容の国際規格)
- [WOFF File Format 1.0](https://www.w3.org/TR/WOFF/)、[WOFF File Format 2.0](https://www.w3.org/TR/WOFF2/) (W3C)
