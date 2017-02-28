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

## 科目移動
現金科目から放送科目へ移動する手順は下記のとおりにやれば取引記録が作成されます。

```perl
my $serializedtx = $tree->cash_move("ROOT/CASH","ROOT/CHANNEL",10102039);
print "TX Data:".unpack('H*',$serializedtx)."\n";
```
まず、その取引記録を[decode-txページ](https://blockchain.info/decode-tx)に貼り付けて内容を確認します。そして[pushtxページ](https://blockchain.info/pushtx)に貼り付けたら送信されます。

上と同じように新しい取引記録を入力します。
```perl
$tree->tx_add(time(),$serializedtx);
```

## 通知作成

送信する前に通知を確認します。[通知種類開設](https://github.com/favioflamingo/libcbitcoin-perl/wiki/%E9%80%9A%E7%9F%A5%E7%A8%AE%E9%A1%9E%E9%96%8B%E8%A8%AD)を再現してみます。
```perl
my $msg = CBitcoin::Tree::Broadcast::serialize("BR_SERVER $channel $uuid $rights");
```

```perl
my $txdata = $tree->broadcast_send("ROOT/CHANNEL","BR_SERVER $channel $uuid $rights");
```