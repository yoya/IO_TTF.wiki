[[Home]] > [[機能|API]]

# 機能

公開メソッドとプロパティ、処理の流れ、既知の制限です。コード例は [[利用方|Usage]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_TTF` (`IO/TTF.php`) | テーブルディレクトリを読む `parse()`、表示する `dump()`、書き出す `build()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き (`getUI16BE()`, `getUI32BE()`, `getData()`, `put*()`, `hexdump()`) |

## メソッド

| メソッド | 内容 |
|---|---|
| `parse($ttfdata, $opts = array())` | フォントのデータを読み、テーブルディレクトリを `_table` に追記する。戻り値は無い。`$opts` は使わない。データが途中で切れていると `IO_Bit_Exception` |
| `dump($opts = array())` | `_table` を 1 行に 1 つ `tag:<タグ> checkSum:<10 進> offset:<10 進> length:<10 進>` の形で標準出力に出す。`$opts['hexdump']` が真なら、先頭に `OffsetTable:` の行とその 12 バイト、各行の後にエントリの 16 バイトと表の中身 (`table data:`) の 16 進ダンプを添える |
| `build($opts = array())` | フォントのバイト列を返す (下の「build の流れ」)。表が入力の外にはみ出している、またはほかの表と重なっていると `IO_Bit_Exception` |

## プロパティ

| 名前 | 内容 |
|---|---|
| `_table` | 表ごとの配列の並び (ファイルの中の順)。各要素は `tag` (4 バイトの文字列), `checkSum`, `offset` (ファイル先頭からの位置), `length` (詰め物を含まない長さ) |
| `_scalerType` | 先頭 4 バイト (sfnt version) を読み飛ばしたときの戻り値で、値ではなく `true` が入る |
| `_offsetTable` | オフセットテーブルの値 (`sfntVersion` (4 バイトの文字列), `numTables`, `searchRange`, `entrySelector`, `rangeShift`)。12 バイトに満たないと `null` |
| `_tableData` | `_table` と同じキーで、表の中身のバイト列。ファイルの外にはみ出していると `null`。書き換えると `build()` に反映される |
| `_tableGap` | `_table` と同じキーで、表の後ろから次の表 (最後はファイルの末尾) までのバイト列 (詰め物など)。ほかの表と重なっていると `null` |
| `_firstGap` | テーブルディレクトリの後ろから最初の表までのバイト列 |
| `_tableDirOffset`, `_ttfdata` | エントリのファイルの中の位置と、parse した入力 (`dump()` の 16 進ダンプ用) |

## サンプル

| ファイル | 内容 |
|---|---|
| `sample/ttfdump.php -f <file> [-h]` | `dump()` の出力。`-h` で 16 進ダンプ付き |
| `sample/ttfrebuild.php -f <file> > <out>` | parse して `build()` した結果を書き出す。例外はメッセージを標準エラーに出して終了コード 1 |

## 処理の流れ

```mermaid
flowchart TD
    A["parse($ttfdata)"] --> B["先頭 4 バイト (sfnt version) を読み飛ばす"]
    B --> C["numTables を UI16BE で読む"]
    C --> D["searchRange, entrySelector, rangeShift (6 バイト) を読み飛ばす"]
    D --> E{"numTables 個読んだ?"}
    E -- いいえ --> F["tag (4 バイト), checkSum, offset, length (UI32BE) を読み、_table に追加"]
    F --> E
    E -- はい --> G["終わり (表の中身は読まない)"]
```

オフセットテーブル (12 バイト) とテーブルディレクトリ (16 バイト × 表の数) だけを解釈するので、表の中身が無いデータでも、ディレクトリまであれば読めます。そのあと例外を出さない形で、オフセットテーブルの値、各表の中身、表と表の間のバイト列を取っておきます (`build()` 用)。バイトの並びは [[TrueType 形式|Format]] の「オフセットテーブルとテーブルレコード」にあります。

## build の流れ

1. 表をファイルの中の順 (`offset` の順。同じ位置なら長さの短い順) に並べる。
2. オフセットテーブルは parse した値のまま (`numTables` だけ `_table` の数) 書き、各エントリは `tag` と `checkSum` をそのまま、`offset` と `length` は計算し直して書く。
3. `_firstGap` のあとに、表の中身 (`_tableData`) と後ろのバイト列 (`_tableGap`) を順に書く。長さが変わった表の後ろは、元の詰め物の代わりに 4 バイト境界までの 0 を入れる。

手を加えなければ入力と同じバイト列になります。

## 既知の制限

- 各表の中身は解釈しません。
- `checkSum` は読むだけで、検証も、build での計算し直しもしません。表を変えて build すると `checkSum` と head の checkSumAdjustment が合わなくなります。
- 表を追加して build することはできません (`_table` から消すことはできます)。searchRange などは表の数を変えても計算し直しません。`offset` と `length` がファイルの中に収まっているかも確かめません。
- sfnt version は確かめません。TrueType Collection (`ttcf`) と WOFF・WOFF2 (`wOFF`, `wOF2`) は、エラーにならずに誤ったテーブルディレクトリを返します。
- 同じオブジェクトで `parse()` を 2 回呼ぶと、`_table` に追記されます。その後の `build()` と 16 進ダンプは正しくありません。
- `sample/ttfdump.php` の `-v`, `-d` は受け付けますが、出力に影響しません。
