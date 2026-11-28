[[Home]] > [[利用方|Usage]]

# 利用方

メソッドとプロパティは [[機能|API]]、表の形は [[TrueType 形式|Format]] にあります。
IO_TTF が読むのはテーブルディレクトリだけなので、表の中身は `offset` と `length` を使って自分で切り出します。下の例はどれも `tests/data/minimal.ttf` (テストで使う合成フォント) で動かした結果です。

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

数は 10 進です。`-f -` で標準入力から読みます。`-h`, `-v`, `-d` は受け付けますが、出力は変わりません。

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

## 注意

- 同じオブジェクトで `parse()` を 2 回呼ぶと `_table` に追記されます。ファイルごとに `new IO_TTF()` してください。
- データが途中で切れていると `parse()` は `IO_Bit_Exception` を投げます。`.ttc` や WOFF は例外にならず誤った結果になるので、先頭 4 バイト (`"\0\1\0\0"`, `"true"`, `"OTTO"`) を自分で確かめてから渡すのが安全です。
