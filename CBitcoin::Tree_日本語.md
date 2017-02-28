# 概要

このモジュールは[BIP32のHD鍵](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)で木を作るためです。この木の枝は会計用語で勘定科目と言えます。


# 木の例
```perl
my $tree = CBitcoin::Tree->new(	
	["ROOT/CHANNEL","ROOT/SERVERS/2/CHANNEL","ROOT/CASH"]
	,{'base directory' => 't/db1', 'id' => 'wallet'}
);
$tree->hdkey_set("ROOT",$secret_xprv);
$tree->max_i('+40');

my $cash_branch = $tree-

```
この例では現金用（ROOT/CASH）・放送用（ROOT/CHANNEL）・サーバー用（ROOT/SERVERS）の3つの枝があります。

## 現金頂く

ビットコインを現金用の科目に扱いたいときに
```perl
my $deposit_address = $tree->deposit("ROOT/CASH");
print "Send Bitcoin Here: $deposit_address\n";
```
## 残高チェック

ビットコインをもらう取引記録をビットコインのネットワークからダウンロードして下記をやります。

```perl
# $txdata from SPV client
# $block_time is an epoch timestamp
my $block_time = time();
$tree->tx_add($block_time,$txdata);
```

現金科目の残高をチェックするときに以下をやります。
```perl
print "Cash Balance: ".$tree->balance()."\n";
```

# 放送

## 放送科目への移動
現金科目から放送科目へ移動する手順は下記のとおりです。

```perl
my $serializedtx = $tree->cash_move("ROOT/CASH","ROOT/CHANNEL",10102039);
```

