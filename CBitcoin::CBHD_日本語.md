# 概要
このモジュールは[BIP32のHD鍵](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)の扱いのためです。

BIP32のHD鍵に関しては、普段は公的・秘密鍵ペアを作成して送受金するという形でビットコインを扱うことです。一つの取引に対してセキュリティのために新しい鍵ペアを使うのがビットコインの世界で常識です。ところが、作った鍵ペアを大切に全部保管しなければお金を失います。それを避けるためには、保管しなければならないデータをできるだけ縮小する方法として、一つのルート鍵ペアを作成して取引用の鍵を計算することにします。その方法で80Bの鍵ペアだけ保管したら大丈夫です。

原則でネットワークがMAINNET（本物の金）に設定されていますが、もし違うネットワークに設定したかったら[CBitcoin](https://github.com/favioflamingo/libcbitcoin-perl/wiki/CBitcoin)のページをご覧ください。

# ルート作成

０から初める場合は下記のとおりでやれば自分のルートを作れます。基本的にはランダム数字の作成は`/dev/random`に限っています。
```perl
my $root = CBitcoin::CBHD->generate();
```
もし既にランダム数字を持っていれば下記のとおりでできます。
```perl
my $root = CBitcoin::CBHD->generate("my magic seed! 123456789012345678901234567890");
```

# 小鍵作成

小鍵というのは下記の関数のとおり親鍵と２つ変数で作られるものです。

```perl
my $child_hard = $root1->deriveChild(1,323);
my $child_soft = $root1->deriveChild(0,46);
```
* 1という変数は"hard"にする選択です。もしその変数が0であれば"soft"にする選択です。
* 323という変数は1から2^31まで入力可能性があります。

## 復旧

```perl
my $xprv_text = 'xprv9vHkqa6EV4sPZHYqZznhT2NPtPCjKuDKGY38FBWLvgaDx45zo9WQRUT3dKYnjwih2yJD9mkrocEZXo1ex8G81dwSM1fwqWpWkeS3v86pgKt';
my $root = CBitcoin::CBHD->new($xprv_text);
```

# 表示

```perl
my $backup_privkey = $root->export_xprv();
```
* バックアップするときに次のような英数字がでるはずです。`xprv9vHkqa6EV4sPZHYqZznhT2NPtPCjKuDKGY38FBWLvgaDx45zo9WQRUT3dKYnjwih2yJD9mkrocEZXo1ex8G81dwSM1fwqWpWkeS3v86pgKt`
もし"soft"のHD鍵であれば公的鍵を出せます。
```perl
my $pub_hdkey = $child_soft->export_xpub();
```
* 次のようになるはずです。`xpub6ASAVgeehLbnwdqV6UKMHVzgqAG8Gr6riv3Fxxpj8ksbH9ebxaEyBLZ85ySDhKiLDBrQSARLq1uNRts8RuJiHjaDMBU4Zn9h8LZNnBC5y4a`

```perl
my $address = $child_soft->address();
print "Address:$address\n";
```
* 表示されるアドレスは`1BvBMSEYstWetqTFn5Au4m4GFg7xJaNVN2`のようになるはずです。

