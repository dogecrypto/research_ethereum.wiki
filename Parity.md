## 概要

Ethereum Client

----
Parity's goal is to be the fastest, lightest, and most secure Ethereum client. We are developing Parity using the sophisticated and cutting-edge Rust programming language. Parity is licensed under the GPLv3, and can be used for all your Ethereum needs.

From Parity Ethereum client version 1.10.0, the User Interface (UI) is accessible in a separate application called Parity UI. To keep using the UI in the browser (deprecated), follow these steps.

By default, Parity will also run a JSONRPC server on 127.0.0.1:8545 and a websockets server on 127.0.0.1:8546. This is fully configurable and supports a number of APIs.

## 利用方法

### 基本的な使い方

メインネットにつなげる

```
parity
```

testnetにつなげる

```
parity --chain ropsten
parity --chain kovan
```

Chainnetは様々なオプションあり

* https://wiki.parity.io/Basic-Usage
* https://wiki.parity.io/Chain-specification

### web3との連携方法

```bash
$ node
> Web3 = require("web3")
> web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"))
> web3.eth.blockNumber
```


## tips

### How to get Parity sync quickly.

The quickest way of syncing Parity client with the top of the chain is achieved using Warp sync in combination with warp-barrier.

To make sure you get the most recent snapshot available and warp sync very close to the top of the chain, Parity >=v1.10.1 supports the flag --warp-barrier [NUM]. Replace [NUM] with the chain’s latest block number minus at least 10,000 blocks. Example: if latest block number is 5,633,123 you should launch parity --warp-barrier 5620000.

Read more about Warp sync (also called fastsync).

### Mode comparision

```
Client / Mode                     | Block Number   | Disk Space | CLI flags                |
==================================|================|============|==========================|
parity light                      | 5_600_000      |  89M       | --light                  |
parity warp pruning fast -ancient | 5_600_000      |  20G       | --no-ancient-blocks      |
parity warp pruning fast          | 5_600_000      |  82G       |                          |
parity pruning fast               | 5_600_000      |  78G       | --no-warp                |
parity pruning fast fatdb trace   | 5_600_000      | 108G       | --fat-db on --tracing on |
parity pruning archive            | 5_600_000      | 1.1T       | --pruning archive        |
```

### link

* https://wiki.parity.io/FAQ#user-interface-wallet-and-dapps
* https://wiki.parity.io/Warp-Sync-Snapshot-Format.html
* https://stats.parity.io/

## 利用状況


* https://www.ethernodes.org/network/1
  * https://www.ethernodes.org/network/1/nodes
  * 自分のIPアドレスとか指定すると、稼働状況が見れる
  * https://github.com/ethereum/ethereumj で実装したとのこと

## link

* https://www.parity.io/
* https://github.com/paritytech/
  * レポジトリ200以上


* https://github.com/parity-js
* https://github.com/parity-js/shell
  * parity ui

* https://paritytech.io/
* https://paritytech.io/blog/

* https://wiki.parity.io
  * なかなか充実している
  * https://github.com/paritytech/wiki
  * https://wiki.parity.io/FAQ
    * FAQ
  * https://wiki.parity.io/Docker
  * https://wiki.parity.io/Mining