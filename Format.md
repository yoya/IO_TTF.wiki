[[Home]] > [[TrueType 形式|Format]]

# TrueType 形式

TrueType フォント (.ttf) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_TTF で読みたい人は「レベル 3」から読んでください。
IO_TTF が読むのは、ファイル先頭のオフセットテーブルとテーブルディレクトリだけです。各表の中身は、このページで形を説明しますが、IO_TTF は解釈しません。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | フォントを使ったことがある人 | TrueType とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | オフセットテーブルとテーブルディレクトリ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | フィールド、表のタグの全一覧、チェックサム、主な表 (head、cmap、loca、glyf、name、post、OS/2) の種別の番号とビット、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、OpenType・TTC・WOFF、Apple と OpenType の違い、落とし穴、安全 (CVE)、道具、うんちく |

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

## 表のタグの一覧

![表のタグの分類](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-table-tags.svg)

OpenType 1.9.1 の「Font Tables」に載っているタグは 50 種です。下の表にはその全部と、Apple の TrueType Reference Manual にだけ載っている 24 種を並べました。表に無いタグも、フォントを作る道具が独自に足すことがあります (`sample.ttf` の `FFTM` は FontForge のもの)。
IO_TTF の扱いはタグによらず同じです。テーブルレコードの 4 項目を読み、中身はバイト列のまま `_tableData` に持ちます。

| タグ | 名前 (仕様の原語) | 分類 | 中身 |
|---|---|---|---|
| `cmap` | Character to glyph mapping | 必須 | 文字コードからグリフ番号への対応。下の「cmap 表」 |
| `head` | Font header | 必須 | フォント全体の情報。下の「head 表」 |
| `hhea` | Horizontal header | 必須 | 横書きの全体の寸法と、`hmtx` の要素数 numberOfHMetrics |
| `hmtx` | Horizontal metrics | 必須 | グリフごとの送り幅と左サイドベアリング。numberOfHMetrics 個より後のグリフは最後の送り幅を使い回し、左サイドベアリングだけが並ぶ |
| `maxp` | Maximum profile | 必須 | グリフ数。TrueType の輪郭では版 1.0 (32 バイト) で、ヒンティングに要る最大値も持つ。CFF の輪郭では版 0.5 (6 バイト、numGlyphs だけ) |
| `name` | Naming table | 必須 | フォント名などの文字列。下の「name 表」 |
| `OS/2` | OS/2 and Windows specific metrics | 必須 | 太さ・幅の分類、Windows 用の寸法、埋め込みの許可 (fsType)。版 0〜5 |
| `post` | PostScript information | 必須 | 斜体の角度、下線の位置、等幅かどうか、グリフ名 (版による。下の「post 表」) |
| `cvt ` | Control Value Table | TrueType の輪郭 (省略可) | 命令から参照する値 (FWORD) の配列 |
| `fpgm` | Font program | TrueType の輪郭 (省略可) | フォントを最初に使うときに 1 度だけ走る命令。関数 (FDEF、IDEF) を定義する |
| `glyf` | Glyph data | TrueType の輪郭 | グリフの輪郭 (2 次ベジェ) と命令 |
| `loca` | Index to location | TrueType の輪郭 | グリフ番号から `glyf` の中の位置。numGlyphs + 1 個 |
| `prep` | Control Value Program | TrueType の輪郭 (省略可) | フォント全体に効く命令。`cvt ` の値を調整する |
| `gasp` | Grid-fitting/Scan-conversion | TrueType の輪郭 (省略可) | 大きさごとに、ヒンティングやグレースケールを使うかの指定 |
| `CFF ` | Compact Font Format 1.0 | CFF の輪郭 | Adobe の Technical Note #5176 (CFF) と #5177 (Type 2 Charstring) の形の輪郭 |
| `CFF2` | Compact Font Format 2.0 | CFF の輪郭 | 3 次ベジェの輪郭。可変フォント用の blend 演算を持てる |
| `VORG` | Vertical Origin | CFF の輪郭 (省略可) | 各グリフの縦書きの原点の y。CFF・CFF2 のフォントだけで使う |
| `SVG ` | The SVG table | SVG・カラー | 一部または全部のグリフを SVG 文書で表す |
| `EBDT` | Embedded bitmap data | ビットマップ | 白黒・グレースケールのビットマップ。仕様では sbits (scaler bitmaps) と呼ぶ |
| `EBLC` | Embedded bitmap location data | ビットマップ | `EBDT` の中の位置。ある大きさのビットマップの組を strike と呼ぶ |
| `EBSC` | Embedded bitmap scaling data | ビットマップ | ほかの strike を拡大縮小して使う指定 (小さい漢字などのため) |
| `CBDT` | Color bitmap data | ビットマップ・カラー | カラーのビットマップ。`EBDT` を上位互換で広げたもの |
| `CBLC` | Color bitmap location data | ビットマップ・カラー | `CBDT` の中の位置。`EBLC` を広げたもの |
| `sbix` | Standard bitmap graphics | ビットマップ・カラー | PNG、JPEG、TIFF などの画像をそのまま持つ |
| `BASE` | Baseline data | 高度な組版 | 用字系や大きさの違うグリフをそろえる基線 |
| `GDEF` | Glyph definition data | 高度な組版 | グリフの分類など、`GSUB` `GPOS` `JSTF` が参照する情報 |
| `GPOS` | Glyph positioning data | 高度な組版 | 位置の調整 (カーニング、マークの付け方)。lookup type は 9 種 (下) |
| `GSUB` | Glyph substitution data | 高度な組版 | グリフの置き換え (合字、アラビア文字の位置による字形)。lookup type は 8 種 (下) |
| `JSTF` | Justification data | 高度な組版 | 両端そろえで行を伸び縮みさせるための置き換えと位置調整 |
| `MATH` | Math layout data | 高度な組版 | 数式の組版に要る寸法と部品 |
| `avar` | Axis variations | 可変フォント | 軸の座標の正規化を曲げる対応 |
| `cvar` | CVT variations | 可変フォント | `cvt ` の値の差分 (TrueType の輪郭だけ) |
| `fvar` | Font variations | 可変フォント | 軸 (太さなど) と名前付きインスタンス |
| `gvar` | Glyph variations | 可変フォント | 輪郭の点の差分 (TrueType の輪郭だけ) |
| `HVAR` | Horizontal metrics variations | 可変フォント | `hmtx` の送り幅などの差分 |
| `MVAR` | Metrics variations | 可変フォント | `OS/2` などにあるフォント全体の寸法の差分 |
| `STAT` | Style attributes | 可変フォント・そのほか | スタイルの属性と `name` の文字列の対応。可変フォントでは必須 |
| `VVAR` | Vertical metrics variations | 可変フォント | `vmtx` の送りの高さなどの差分 |
| `COLR` | Color table | カラー | ほかのグリフを重ねるなどして色を付ける構成 |
| `CPAL` | Color palette table | カラー | パレット。色は sRGB の BGRA 各 8 ビット |
| `DSIG` | Digital signature | そのほか | 電子署名 |
| `hdmx` | Horizontal device metrics | そのほか | ピクセル数ごとの整数の送り幅 (TrueType の輪郭)。可変フォントでは使わない |
| `kern` | Kerning | そのほか | 旧式のカーニング。CFF の輪郭では使えず `GPOS` を使う。Apple の拡張版は OpenType の対象外 |
| `LTSH` | Linear threshold data | そのほか | グリフごとの、送り幅が線形に拡大縮小すると見なせるピクセル数 |
| `MERG` | Merge | そのほか | 隣り合うグリフを、まとめてからアンチエイリアスするかの指定 |
| `meta` | Metadata | そのほか | 4 文字タグで種類を分けたメタデータ |
| `PCLT` | PCL 5 data | そのほか | HP のプリンタ言語 PCL 5 との互換用。使わないよう強く勧められている |
| `VDMX` | Vertical device metrics | そのほか | Windows 用の、ピクセル数ごとの最大の高さ (TrueType の輪郭)。可変フォントでは使わない |
| `vhea` | Vertical header | そのほか | 縦書き (CJK など) の全体の寸法 |
| `vmtx` | Vertical metrics | そのほか | グリフごとの送りの高さと上サイドベアリング |
| `acnt` | Accent Attachment | Apple | |
| `ankr` | Anchor Point | Apple | |
| `bdat` | Bitmap Data | Apple | |
| `bhed` | Bitmap Font Header | Apple | |
| `bloc` | Bitmap Location | Apple | |
| `bsln` | Baseline | Apple | |
| `fdsc` | Font Descriptors | Apple | |
| `feat` | Feature Name | Apple | |
| `fmtx` | Font Metrics | Apple | |
| `fond` | Font Family Compatibility | Apple | 古い Mac のリソース `FOND` と `NFNT` に代わるもの (OS X 10.6 から) |
| `gcid` | Glyph to CID Mapping | Apple | |
| `hvgl` | (Hierarchical Variation Fonts) | Apple | HVF のグリフと部品。リトルエンディアンで、IEEE 754 の浮動小数点を含む |
| `hvpm` | (Hierarchical Variation Fonts) | Apple | `hvgl` の部品を描くときに差し替える対応。リトルエンディアン |
| `just` | Justification | Apple | |
| `kerx` | Extended kerning | Apple | |
| `lcar` | Ligature Caret | Apple | |
| `ltag` | Language Tag | Apple | |
| `mort` | Glyph Metamorphosis | Apple | |
| `morx` | Extended Glyph Metamorphosis | Apple | |
| `opbd` | Optical Bounds | Apple | |
| `prop` | Glyph Properties | Apple | |
| `trak` | Tracking | Apple | |
| `xref` | Cross-reference | Apple | |
| `Zapf` | The Zapf table | Apple | |

Apple の欄の名前は各ページの題名です。説明の空いたものは、このページでは中身まで確かめていません。

### GSUB と GPOS の lookup type

`GSUB` と `GPOS` は、処理 (lookup) の種類を番号で区別します。

| 番号 | GSUB (置き換え) | GPOS (位置調整) |
|---|---|---|
| 1 | single: 1 個を 1 個に | single adjustment: 1 個の位置や送り幅 |
| 2 | multiple: 1 個を複数に | pair adjustment: 2 個の組 (カーニング) |
| 3 | alternate: 1 個を候補の 1 つに | cursive attachment: 筆記体のつなぎ |
| 4 | ligature: 複数を 1 個に (合字) | mark-to-base: 基本字にマークを付ける |
| 5 | contextual: 前後関係で置き換え | mark-to-ligature: 合字にマークを付ける |
| 6 | chained contexts: 前後の並びを見て置き換え | mark-to-mark: マークにマークを付ける |
| 7 | extension: 32 ビットのオフセットで別の型を指す | contextual: 前後関係で調整 |
| 8 | reverse chained contexts single: 後ろから処理する 1 対 1 | chained contexts: 前後の並びを見て調整 |
| 9 | なし | extension: 32 ビットのオフセットで別の型を指す |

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

## cmap 表: プラットフォーム、エンコーディング、形式

![cmap 表と形式 4 のサブテーブル](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-cmap-format4.svg)

`cmap` の先頭は版 (0) とサブテーブルの数で、その後に「プラットフォーム ID、エンコーディング ID、サブテーブルへのオフセット (cmap の先頭から)」の 8 バイトのレコードが並びます。レコードはプラットフォーム ID、エンコーディング ID、サブテーブルの language の順に並べ、同じ組を 2 度使えません。

| プラットフォーム ID | 名前 | エンコーディング ID |
|---|---|---|
| 0 | Unicode | 0: Unicode 1.0 (廃止)、1: Unicode 1.1 (廃止)、2: ISO/IEC 10646 (廃止)、3: Unicode 2.0 以降の BMP だけ (形式 4、6)、4: Unicode 2.0 以降の全体 (形式 10、12)、5: 異体字シーケンス (形式 14 専用)、6: Unicode 全体 (形式 13 専用) |
| 1 | Macintosh | Mac の script manager の番号 (0 が Roman)。いまの Apple の環境では使わないよう勧められている |
| 2 | ISO (廃止) | 0: 7 ビット ASCII、1: ISO 10646、2: ISO 8859-1 |
| 3 | Windows | 0: Symbol、1: Unicode BMP、2: ShiftJIS、3: PRC、4: Big5、5: Wansung、6: Johab、7〜9: 予約、10: Unicode 全体 |
| 4 | Custom | 0〜255: 元の Type 1 フォントの .PFM にあった Windows の charset。新しいフォントでは使わない |
| 240〜255 | 利用者定義 | 登録されたプラットフォームには割り当てない |

language の欄は Macintosh (1) のときだけ意味を持ち、Mac の言語 ID に 1 を足した値 (言語によらないなら 0) を入れます。ほかのプラットフォームでは 0 です。Windows で Unicode の BMP だけを持つフォントは (3, 1) と形式 4 を使い、BMP の外の文字は (3, 10) で持ちます。

サブテーブルの形式 (先頭の uint16) は 9 種です。

| 形式 | 名前 (原語) | 中身 |
|---|---|---|
| 0 | Byte encoding table | 1 バイトの文字コード 256 個からグリフ番号 (1 バイト) への表。古い Mac の標準 |
| 2 | High byte mapping through table | 日本・中国・韓国の 1 バイトと 2 バイトが混じる符号化用。いまはほぼ使わない |
| 4 | Segment mapping to delta values | 区間ごとに差分 (idDelta) か配列で引く。BMP の標準 |
| 6 | Trimmed table mapping | 連続した 1 区間の 16 ビットの文字コードの表 |
| 8 | mixed 16-bit and 32-bit coverage | 16 ビットと 32 ビットの混在。ほぼ使われず、使わないよう勧められている |
| 10 | Trimmed array | 形式 6 の 32 ビット版。Windows は対応していない |
| 12 | Segmented coverage | 区間 (32 ビット) ごとに先頭のグリフ番号を持つ。BMP の外も含む標準 |
| 13 | Many-to-one range mappings | 形式 12 と同じ形で、区間の全部の文字を 1 つのグリフに対応させる。last resort フォント用 |
| 14 | Unicode variation sequences | 異体字シーケンス (基底文字 + 異体字セレクタ) の対応。(0, 5) の下でだけ使う |

形式 4 の決まりは次のとおりです。

- 区間は endCode の昇順に並べ、最後の区間は startCode も endCode も 0xFFFF にします。探索を止めるための番兵で、対応する文字が無くても省けません。
- idRangeOffset が 0 の区間では、グリフ番号は (文字コード + idDelta) を 65536 で割った余りです。
- 引いた値が 0 なら、グリフ 0 (.notdef) を表します。

tests/data の `minimal.ttf` の `cmap` は、この番兵の区間だけの最小の形です。

```
000000ac: 0000 0001 0003 0001 0000 000c 0004 0018  ................
000000bc: 0000 0002 0002 0000 0000 ffff 0000 ffff  ................
000000cc: 0001 0000                                ....
```

segCountX2 は区間の数の 2 倍 (`00 02` で 1 区間)、endCode と startCode が `ff ff`、idDelta が `00 01` です。U+FFFF を引くと (0xFFFF + 1) mod 65536 = 0 で、.notdef になります。

## name 表の名前 ID

`name` 表は、プラットフォーム ID、エンコーディング ID、言語 ID、名前 ID、長さ、オフセットのレコードと、文字列の置き場からなります。版 0 は数値の言語 ID だけを、版 1 は 0x8000 以上の言語 ID で言語タグの文字列 (langTagRecord) を指せます。Windows (プラットフォーム 3) の文字列は UTF-16BE です (エンコーディング 3、4、5 のときだけ、コードページ 936、950、949)。

| 名前 ID | 中身 |
|---|---|
| 0 | 著作権表示 |
| 1 | ファミリ名 (通常、太字、斜体、太字斜体の 4 つまでで 1 ファミリ) |
| 2 | サブファミリ名 (Regular、Bold など) |
| 3 | フォントを一意に表す名前 |
| 4 | フル名 (ファミリ名とサブファミリ名を合わせたもの) |
| 5 | 版の文字列。`Version <数>.<数>` で始める |
| 6 | PostScript 名 |
| 7 | 商標 |
| 8 | 製造者名 |
| 9 | デザイナー |
| 10 | 説明 |
| 11 | ベンダーの URL |
| 12 | デザイナーの URL |
| 13 | ライセンスの説明 |
| 14 | ライセンス情報の URL |
| 15 | 予約 |
| 16 | タイポグラフィック・ファミリ名 (4 つより多い太さ・幅のファミリ用) |
| 17 | タイポグラフィック・サブファミリ名 |
| 18 | Compatible Full (Macintosh だけ) |
| 19 | 見本の文字列 |
| 20 | PostScript の CID findfont 名 |
| 21 | WWS ファミリ名 (太さ、幅、斜体の 3 つで分けるファミリ) |
| 22 | WWS サブファミリ名 |
| 23 | 明るい背景用のパレット (`CPAL` のラベルに使う) |
| 24 | 暗い背景用のパレット |
| 25 | 可変フォントの PostScript 名の接頭辞 |
| 26〜255 | 標準の名前のための予約 |
| 256〜32767 | フォント固有の名前 (レイアウトの機能などから参照する) |

Windows は `head` の fontRevision ではなく、名前 ID 5 の文字列でフォントの版を比べます。

## head 表のビット

flags (位置 16、uint16):

| ビット | OpenType での意味 |
|---|---|
| 0 | 基線が y = 0 |
| 1 | 左サイドベアリングの点が x = 0 (xMin と左サイドベアリングが等しい)。可変フォントでは必須 |
| 2 | 命令がポイント数によって変わることがある |
| 3 | 内部の計算で ppem を整数にする。ヒンティングしたフォントでは強く勧める |
| 4 | 命令が送り幅を変えることがある (線形に拡大縮小しない) |
| 5 | OpenType では使わない。可変フォントでは 0 にする |
| 6〜10 | OpenType では使わず 0 にする (Apple の仕様では意味がある。レベル 4) |
| 11 | 変換や圧縮 (WOFF 2.0 など) を通っていて、元のファイルとバイト単位では同じでない |
| 12 | 変換されたフォント (互換の寸法を出す) |
| 13 | ClearType 向けに調整してある |
| 14 | last resort フォント。cmap の対応は「その文字に対応している」ことを表さない |
| 15 | 予約 (0) |

macStyle (位置 44) はビット 0 から順に太字、斜体、下線、輪郭、影、縮小、拡張で、7〜15 は予約です。`OS/2` の fsSelection と合わせ、Windows は fsSelection の方を使います。

## glyf 表のフラグ

![glyf 表のフラグのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-glyf-flags.svg)

グリフの先頭は numberOfContours (int16)、xMin、yMin、xMax、yMax の 10 バイトです。numberOfContours が 0 以上なら単純グリフで、各輪郭の最後の点の番号、命令の長さと命令、点のフラグ、x 座標、y 座標が続きます。負なら複合グリフで、-1 を使うよう勧められています。

- 点のフラグは REPEAT_FLAG で同じ値のくり返しを縮め、座標は前の点からの差分を 1 バイトか 2 バイトで持ちます (または持たない)。曲線は 2 次ベジェで、ON_CURVE_POINT が 0 の点が制御点です。
- 複合グリフは、部品ごとに flags、glyphIndex、引数 2 つ (と拡大率) が並び、MORE_COMPONENTS が 0 の部品で終わります。最初の部品では ARGS_ARE_XY_VALUES を必ず 1 にします。
- 部品の入れ子は許されていて、深さの最大は `maxp` の maxComponentDepth に入れます。参照は輪 (循環) になってはならず、最後は単純グリフにたどり着く必要があります。
- SCALED_COMPONENT_OFFSET と UNSCALED_COMPONENT_OFFSET のどちらも立っていないときの扱いは実装に任されていて、Microsoft と Apple はどちらも UNSCALED と同じ扱いです。

## post 表の版

| 値 | 版 | 中身 |
|---|---|---|
| `00 01 00 00` | 1.0 | グリフがちょうど Mac の標準の 258 個で、名前をフォントに持たない |
| `00 02 00 00` | 2.0 | グリフごとの名前の番号。0〜257 は Mac の標準の名前、258 以上は 258 を引いて表の末尾の Pascal 文字列を指す |
| `00 02 50 00` | 2.5 | 廃止 |
| `00 03 00 00` | 3.0 | グリフ名を持たない。CFF (版 1) の輪郭のフォントはこれだけを使う |

`maxp` (`00 00 50 00` が 0.5)、`post`、`vhea` (`00 01 10 00` が 1.1) の版は Version16Dot16 という型で、上位 16 ビットが主版、下位 16 ビットの上の桁から 10 進の数字を 4 ビットずつ入れます。固定小数点 (Fixed) として読むと 0.5 にはなりません。`otto.otf` の `maxp` は 6 バイトの版 0.5 です。

```
00000078: 0000 5000 0001 0000                      ..P.....
```

## OS/2 表の fsType (埋め込みの許可)

| 値 | 意味 |
|---|---|
| 0 | Installable: 埋め込んで、相手の環境に恒久的にインストールしてよい |
| 0x0002 | Restricted License: 持ち主の許可なく埋め込みも交換もしない |
| 0x0004 | Preview & Print: 埋め込んで、表示と印刷のために一時的に読み込んでよい (文書は読み取り専用) |
| 0x0008 | Editable: 埋め込んで、編集もできる |
| 0x0100 | No subsetting: 部分集合にして埋め込まない |
| 0x0200 | Bitmap embedding only: ビットマップだけを埋め込める |

ビット 0〜3 は版 3 (OpenType 1.4) から「1 つだけ立てる」決まりになりました。版 0〜2 では、複数立っていれば最も緩いものを採ると書かれていました。

## 特別な値

| 値 | 場所 | 意味 |
|---|---|---|
| `5F 0F 3C F5` | `head` の magicNumber | 固定の値 |
| 0xB1B0AFBA | `head` の checksumAdjustment | ファイル全体のチェックサムとの和がこの値になるように入れる。コレクションの中では使わない (0 でもよい) |
| `00 01 00 00` `OTTO` `true` `typ1` | sfntVersion | 上の「オフセットテーブルとテーブルレコード」 |
| `ttcf` `wOFF` `wOF2` | ファイルの先頭 | コレクション、WOFF、WOFF2 |
| 0x0000 | 各表の中の Offset16 など | NULL。そのサブテーブルが無いことを表し、仕様で許された所でだけ使う |
| 0 | グリフ番号 | .notdef。cmap に無い文字に出す |
| loca[n] = loca[n+1] | `loca` | グリフ n に輪郭も命令も無い (空白など) |
| numGlyphs + 1 個目 | `loca` | 最後のグリフの長さを出すための番兵 |
| -1 | `glyf` の numberOfContours | 複合グリフ (負なら複合) |
| 0xFFFF | `cmap` 形式 4 の最後の区間 | 探索を止める番兵 |
| 258 | `post` 版 2.0 の名前の番号 | これより小さければ Mac の標準の名前 |
| numberOfHMetrics | `hhea` | `hmtx` で送り幅を持つグリフの数。後ろは最後の送り幅を使い回す |
| 0x20〜0x7E | タグの各バイト | 印字できる ASCII だけ。空白は末尾の詰めにだけ使う |
| 予約ビット・予約欄 | 各表 | 書くときは 0。読むときは見ない |
| 240〜255 | プラットフォーム ID | 利用者定義 |
| 0x8000 以上 | `name` の言語 ID | 版 1 の言語タグを指す |

表のパディングは `minimal.ttf` でも見られます。`cvt ` は長さ 6 (`00 00` `00 64` `ff 9c` の 3 つの FWORD) なので、次の表が 4 バイト境界から始まるように 0 が 2 バイト入ります。

```
000000d0: 0000 0064 ff9c 0000                      ...d....
```

その次の `glyf` は長さ 0 で、位置 216 は `head` と同じです。長さ 0 の表は場所を取らないので、ほかの表と位置が重なります。IO_TTF の `parse()` は、位置が同じなら長さの短い方を先に並べて扱います。

`head` の checksumAdjustment は `minimal.ttf` では 0x44941FCD です。ファイル全体を 4 バイトずつ足すと 0xB1B0AFBA になり、手順どおりです。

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

## Apple の仕様と OpenType の違い

同じ sfnt でも、Apple の TrueType Reference Manual と OpenType の仕様では決まりが少しずつ違います。

| 項目 | Apple (TrueType Reference Manual) | OpenType 1.9.1 |
|---|---|---|
| sfntVersion | `true` と 0x00010000 を TrueType と見なす。Apple の環境だけ向けなら `true` を勧め、Windows や Adobe の製品向けは 0x00010000 でなければならない | 0x00010000 か `OTTO`。`true` と `typ1` は使わない |
| 必須の表 | TrueType フォントでは `cmap` `glyf` `head` `hhea` `hmtx` `loca` `maxp` `name` `post`。`OS/2` は省略可 (OS/2 で使うなら必要)。ビットマップだけのフォントは `head` `hhea` `hmtx` も持たないことがある | `cmap` `head` `hhea` `hmtx` `maxp` `name` `OS/2` `post` の 8 つ |
| unitsPerEm | 64〜16384、2 のべき | 16〜16384、TrueType の輪郭では 2 のべきを勧める |
| head の flags のビット 5〜10 | 縦書き、右から左の字、AAT の変形など、意味がある | 使わず 0 にする |
| タグ | 小文字だけのタグは Apple の予約 | 独自のタグは Microsoft に知らせるよう求める |
| `kern` | 拡張した版がある | 拡張は対象外 |
| バイト順 | `hvgl` と `hvpm` だけはリトルエンディアン | すべてビッグエンディアン |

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
- searchRange、entrySelector、rangeShift は numTables から計算できます。仕様は、誤った値が攻撃の糸口になりうるので、読む側はこれらを信じず numTables から求め直すよう強く勧めています。

フォントの処理系の脆弱性で、実際の攻撃に使われたもの:

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2011-3402 | Windows の win32k.sys | TrueType フォントの解析の脆弱性。Word 文書や Web ページの細工したフォントで任意のコードを実行できた。2011 年 11 月に Duqu が使った |
| CVE-2015-2426 | Windows の atmfd.dll (Adobe Type Manager Library) | 細工した OpenType フォントによるバッファアンダーフロー |
| CVE-2023-41990 | Apple の各 OS | フォントの処理で任意のコードを実行できた。Kaspersky によると、Operation Triangulation の iMessage の添付が、Apple だけの非公開の TrueType 命令 ADJUST の脆弱性を突いていた。この命令は 1990 年代の初めからあり、修正で取り除かれた |
| CVE-2025-27363 | FreeType 2.13.0 以下 | TrueType GX・可変フォントの部品 (subglyph) の解析で、符号付き short を符号なしに入れて足し算が回り込み、小さすぎるヒープに書き込んだ |

4 つとも、米 CISA の「悪用が確認された脆弱性 (KEV)」のカタログに載っています。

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

## うんちく

![sfnt の系譜](https://raw.githubusercontent.com/wiki/yoya/IO_TTF/images/ttf-history.svg)

- 開発名: Microsoft の「A brief history of TrueType」によると、TrueType の開発名は最初が Bass (拡大縮小できるフォントなので、うろこ (scale) のある魚) で、のちに Royal になりました。Apple は Adobe の Type 1 へのフォントごとの使用料を避け、その技術的な制約を解くために作ったとされています。
- OpenType の別名: OpenType は「TrueType Open version 2」とも呼ばれ、Microsoft の TrueType Open に Adobe と組んで Type 1 のデータを入れられるようにしたものです。OpenType 1.0 の仕様は 1997 年に出ました。
- コレクションと漢字: OpenType の仕様は、TTC の使い道の例として、かなの字形だけが違い漢字は同じ日本語フォント 2 つを挙げています。`glyf` を 1 つにまとめ、`cmap` だけをフォントごとに持てば、漢字の輪郭を 2 度持たずに済みます。
- 芦の異体字: `cmap` 形式 14 の説明には、「芦」(U+82A6) と異体字セレクタ U+E0100、U+E0101 の組を Default UVS と Non-Default UVS に振り分ける例が載っています。同じ文字コードのまま、異体字セレクタで字形を選び分けます。
- Big5 なのに UTF-16BE: `name` 表の仕様には、Windows 95 の繁体字中国語版にあった MingLi で、Big5 (3, 4) の文字列のうち名前 ID 2 だけが UTF-16BE だった例が書かれています。Windows GDI などは、この例外を受け入れています。
- 非公開の命令: CVE-2023-41990 で使われた ADJUST は、Apple の TrueType 命令のうち文書に載っていないものでした (上の「安全」)。TrueType Reference Manual の命令の一覧にはありません。

## 仕様

- [OpenType specification](https://learn.microsoft.com/en-us/typography/opentype/spec/) (Microsoft。sfnt の構造は [OpenType font file](https://learn.microsoft.com/en-us/typography/opentype/spec/otff)、各表は同じところにある)
- [TrueType Reference Manual](https://developer.apple.com/fonts/TrueType-Reference-Manual/) (Apple)
- ISO/IEC 14496-22 (Open Font Format。OpenType と同じ内容の国際規格)
- [WOFF File Format 1.0](https://www.w3.org/TR/WOFF/)、[WOFF File Format 2.0](https://www.w3.org/TR/WOFF2/) (W3C)
- 各表の仕様 (Microsoft): [cmap](https://learn.microsoft.com/en-us/typography/opentype/spec/cmap)、[head](https://learn.microsoft.com/en-us/typography/opentype/spec/head)、[name](https://learn.microsoft.com/en-us/typography/opentype/spec/name)、[post](https://learn.microsoft.com/en-us/typography/opentype/spec/post)、[glyf](https://learn.microsoft.com/en-us/typography/opentype/spec/glyf)、[maxp](https://learn.microsoft.com/en-us/typography/opentype/spec/maxp)、[hmtx](https://learn.microsoft.com/en-us/typography/opentype/spec/hmtx)、[OS/2](https://learn.microsoft.com/en-us/typography/opentype/spec/os2)、[GSUB](https://learn.microsoft.com/en-us/typography/opentype/spec/gsub)、[GPOS](https://learn.microsoft.com/en-us/typography/opentype/spec/gpos)、[kern](https://learn.microsoft.com/en-us/typography/opentype/spec/kern)
- Apple の表の一覧と sfntVersion: [TrueType Reference Manual, Chapter 6 Font Tables](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6.html)、[head](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6head.html)、[fond](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6fond.html)、[hvgl](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6hvgl.html)、[hvpm](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6hvpm.html)、[輪郭 (2 次ベジェ)](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM01/Chap1.html)、[命令の一覧](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM05/Chap5.html)
- [A brief history of TrueType](https://learn.microsoft.com/en-us/typography/truetype/history)、[OpenType overview](https://learn.microsoft.com/en-us/typography/opentype/) (Microsoft)
- CVE: [CVE-2011-3402](https://nvd.nist.gov/vuln/detail/CVE-2011-3402)、[CVE-2015-2426](https://nvd.nist.gov/vuln/detail/CVE-2015-2426)、[CVE-2023-41990](https://nvd.nist.gov/vuln/detail/CVE-2023-41990)、[CVE-2025-27363](https://nvd.nist.gov/vuln/detail/CVE-2025-27363) (NVD)、[Operation Triangulation: The last (hardware) mystery](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/) (Kaspersky)
