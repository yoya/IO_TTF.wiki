# 紹介

IO_TTF は、TrueType フォント (.ttf) のテーブルディレクトリを読んでダンプする PHP ライブラリです。
ファイル先頭のオフセットテーブルとテーブルディレクトリを配列に読み込み (`parse()`)、1 行ずつ表示し (`dump()`)、書き出します (`build()`)。各表 (head, cmap, glyf など) の中身は解釈しません。初期の試作で、クラスは 1 つ、メソッドは 3 つだけです。
バイト単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.4 以降と IO_Bit (`^4.0`) が必要です。

```
% composer require yoya/io_ttf
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_TTF.git
% php -d include_path=.:IO_Bit:IO_TTF IO_TTF/sample/ttfdump.php -f input.ttf
```

`IO/TTF.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## できること

- オフセットテーブルから表の数を読み、テーブルディレクトリ (表ごとのタグ・チェックサム・位置・長さ) を `_table` 配列に入れる
- テーブルディレクトリを `tag:... checkSum:... offset:... length:...` の形で 1 行ずつ表示する (`sample/ttfdump.php`。`-f -` で標準入力。`-h` でオフセットテーブル、各エントリ、各表の中身のバイト列を 16 進ダンプで添える)
- 表の中身 (`_tableData`) を差し替えて書き出す (`build()`。表の位置と長さ、表の数は計算し直す。手を加えなければ入力と同じバイト列。`sample/ttfrebuild.php`)
- sfnt version を確かめないので、OpenType (`.otf`、`OTTO`) のテーブルディレクトリも同じように読める

## できないこと

- 各表の中身の解釈 (位置と長さは分かるので、自分で切り出して読むことはできる。[[利用方|Usage]] に例)
- チェックサムの検証と、build での計算し直し (表を変えると checkSum と head の checkSumAdjustment は合わなくなる)
- 表の追加 (build できるのは差し替えと削除だけ)
- TrueType Collection (`.ttc`)、WOFF・WOFF2 (エラーにならずに誤った結果を返す)

ほかの制限は [[機能|API]] の「既知の制限」と [README の「既知の制限」](https://github.com/yoya/IO_TTF#既知の制限) にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [利用方](https://github.com/yoya/IO_TTF/wiki/Usage) | テーブルディレクトリを読む・16 進ダンプ・表を切り出す・チェックサムを確かめる・表を書き換えて書き出すコード例 |
| [機能](https://github.com/yoya/IO_TTF/wiki/API) | メソッドとプロパティ、parse と build の流れ、既知の制限 |
| [TrueType 形式](https://github.com/yoya/IO_TTF/wiki/Format) | TrueType の構造の解説 (入門から実務まで、図付き) |

規模が小さいので、設計の説明は [[機能|API]] にまとめています。

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |

IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。`tests/data/` の合成フォント (`tests/data/make.php` で作り直せる) を使い、失敗すると終了コード 1 を返します。
