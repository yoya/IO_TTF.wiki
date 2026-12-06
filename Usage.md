[[Home]] > [[利用方|Usage]]

# 利用方

メソッドとプロパティは [[機能|API]]、表の形は [[TrueType 形式|Format]] にあります。
IO_TTF が解釈するのはテーブルディレクトリだけなので、表の中身は `offset` と `length` を使って自分で切り出します。下の例はどれも `tests/data/minimal.ttf` (テストで使う合成フォント) で動かした結果です。

## テーブルディレクトリを表示する

```
% php sample/ttfdump.php -f tests/data/minimal.ttf
tag:cmap checkSum:786470 offset:172 length:36
tag:cvt  checkSum:4288413796 offset:208 length:6
tag:glyf checkSum:0 offset:216 length:0
tag:head checkSum:523278241 offset:216 length:54
(略)
tag:post checkSum:4288610354 offset:376 length:32
```

数は 10 進です。`-f -` で標準入力から読みます。`-v`, `-d` は受け付けますが、出力は変わりません。

## バイト列を 16 進で見る (-h)

`-h` を付けると、先頭にオフセットテーブルの行とその 12 バイト、各行の後にそのエントリの 16 バイトと、表の中身 (`table data:`) を出します。

```
% php sample/ttfdump.php -f tests/data/minimal.ttf -h
OffsetTable: sfntVersion:0x00010000 numTables:10 searchRange:128 entrySelector:3 rangeShift:32
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  00 01 00 00 00 0a 00 80  00 03 00 20                          
tag:cmap checkSum:786470 offset:172 length:36
(略)
tag:cvt  checkSum:4288413796 offset:208 length:6
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000010                                       63 76 74 20              cvt 
0x00000020  ff 9c 00 64 00 00 00 d0  00 00 00 06                 d        
  table data:
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x000000d0  00 00 00 64 ff 9c                                    d  
(略)
```

PHP からは `$ttf->dump(array('hexdump' => true))` で同じものが出ます。表の中身がファイルの外にはみ出しているときは、ある分だけを出します。

## 表をタグで引く

`_table` はファイルの中の順の配列なので、タグで引くときは連想配列に詰め直します。

```php
require_once 'IO/TTF.php';

$data = file_get_contents('input.ttf');
$ttf = new IO_TTF();
$ttf->parse($data);

$tables = array();
foreach ($ttf->_table as $t) {
    $tables[$t['tag']] = $t;   // tag は 4 バイトの文字列 ("cvt " は末尾が空白)
}
$head = substr($data, $tables['head']['offset'], $tables['head']['length']);
```

## 表の中の値を読む (head の unitsPerEm)

切り出した位置から先は IO_Bit で読めます。head 表は先頭から version, fontRevision, checkSumAdjustment, magicNumber (各 4 バイト), flags (2 バイト), unitsPerEm (2 バイト) の順です。

```php
$bit = new IO_Bit();
$bit->input($data);
$bit->setOffset($tables['head']['offset'] + 12, 0);  // magicNumber の位置
printf("magicNumber: 0x%08X\n", $bit->getUI32BE());
$bit->incrementOffset(2, 0);                          // flags を飛ばす
echo "unitsPerEm: ", $bit->getUI16BE(), "\n";
```

```
magicNumber: 0x5F0F3CF5
unitsPerEm: 1000
```

## チェックサムを確かめる

IO_TTF はチェックサムを検証しないので、必要なら自分で計算して比べます。表を 4 バイトの倍数まで 0 で埋め、ビッグエンディアンの 32 ビット整数として足します (桁あふれは捨てる)。head 表は checkSumAdjustment (先頭から 8 バイト目) を 0 として計算します。

```php
foreach ($ttf->_table as $t) {
    $body = substr($data, $t['offset'], $t['length']);
    if ($t['tag'] === 'head') {
        $body = substr_replace($body, "\0\0\0\0", 8, 4);
    }
    $body .= str_repeat("\0", (4 - strlen($body) % 4) % 4);
    $sum = 0;
    foreach (unpack('N*', $body) as $v) {
        $sum = ($sum + $v) & 0xFFFFFFFF;
    }
    printf("%s %s\n", $t['tag'], ($sum === $t['checkSum']) ? 'ok' : 'NG');
}
```

```
cmap ok
cvt  ok
(略)
post ok
```

`checkSum` は符号無しの整数で入るので (0x7FFFFFFF を超えても負にならない)、そのまま `===` で比べられます (64 ビットの PHP の場合)。

## 表を書き換えて書き出す

表の中身は `_tableData` に `_table` と同じキーで入っています。差し替えて `build()` すると、表の位置と長さを計算し直したフォントのバイト列が返ります。

```php
require_once 'IO/TTF.php';

$ttf = new IO_TTF();
$ttf->parse(file_get_contents('tests/data/minimal.ttf'));
foreach ($ttf->_table as $i => $t) {
    if ($t['tag'] === 'cvt ') {
        $ttf->_tableData[$i] .= "\0\x10\0\x20";   // cvt に FWORD を 2 つ足す (6 -> 10 バイト)
    }
}
file_put_contents('out.ttf', $ttf->build());
```

```
% php sample/ttfdump.php -f out.ttf
tag:cmap checkSum:786470 offset:172 length:36
tag:cvt  checkSum:4288413796 offset:208 length:10
tag:glyf checkSum:0 offset:220 length:0
tag:head checkSum:523278241 offset:220 length:54
(略)
tag:post checkSum:4288610354 offset:380 length:32
```

cvt の後ろは 4 バイト境界まで 0 で埋め直されるので、後ろの表は 4 バイトずれます。`checkSum` と head の checkSumAdjustment は計算し直さないので、必要なら上の「チェックサムを確かめる」と同じ計算で直してください。表を消すときは `_table` から `unset()` します。

何も変えずに書き出すと入力と同じバイト列になります。`sample/ttfrebuild.php` はこれをするだけのサンプルです。

```
% php sample/ttfrebuild.php -f tests/data/minimal.ttf > out.ttf
% cmp tests/data/minimal.ttf out.ttf && echo same
same
```

## 注意

- 同じオブジェクトで `parse()` を 2 回呼ぶと `_table` に追記されます (その後の `build()` と `-h` のダンプは正しくなりません)。ファイルごとに `new IO_TTF()` してください。
- データが途中で切れていると `parse()` は `IO_Bit_Exception` を投げます。`.ttc` や WOFF は例外にならず誤った結果になるので、先頭 4 バイト (`"\0\1\0\0"`, `"true"`, `"OTTO"`) を自分で確かめてから渡すのが安全です。
