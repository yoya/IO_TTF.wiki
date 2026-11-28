[[Home]] > [[機能|API]]

# 機能

公開メソッドとプロパティ、処理の流れ、既知の制限です。コード例は [[利用方|Usage]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_TTF` (`IO/TTF.php`) | テーブルディレクトリを読む `parse()` と、表示する `dump()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み込み (`getUI16BE()`, `getUI32BE()`, `getData()`) |

## メソッド

| メソッド | 内容 |
|---|---|
| `parse($ttfdata, $opts = array())` | フォントのデータを読み、テーブルディレクトリを `_table` に追記する。戻り値は無い。`$opts` は使わない。データが途中で切れていると `IO_Bit_Exception` |
| `dump()` | `_table` を 1 行に 1 つ `tag:<タグ> checkSum:<10 進> offset:<10 進> length:<10 進>` の形で標準出力に出す |

## プロパティ

| 名前 | 内容 |
|---|---|
| `_table` | 表ごとの配列の並び (ファイルの中の順)。各要素は `tag` (4 バイトの文字列), `checkSum`, `offset` (ファイル先頭からの位置), `length` (詰め物を含まない長さ) |
| `_scalerType` | 先頭 4 バイト (sfnt version) を読み飛ばしたときの戻り値で、値ではなく `true` が入る |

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

オフセットテーブル (12 バイト) とテーブルディレクトリ (16 バイト × 表の数) だけを読むので、表の中身が無いデータでも、ディレクトリまであれば読めます。バイトの並びは [[TrueType 形式|Format]] の「オフセットテーブルとテーブルレコード」にあります。

## 既知の制限

- 各表の中身は解釈せず、build もありません。
- `checkSum` は読むだけで、検証しません。`offset` と `length` がファイルの中に収まっているかも確かめません。
- sfnt version は確かめません。TrueType Collection (`ttcf`) と WOFF・WOFF2 (`wOFF`, `wOF2`) は、エラーにならずに誤ったテーブルディレクトリを返します。
- 同じオブジェクトで `parse()` を 2 回呼ぶと、`_table` に追記されます。
- `sample/ttfdump.php` の `-h`, `-v`, `-d` は受け付けますが、出力に影響しません。
