## 概要

Ethereum Client、昔はethereumjs-testrpcという名前だったっぽい。

Ethereumのローカル開発環境としてかなり便利、

* https://github.com/trufflesuite/ganache-cli
* https://truffleframework.com/docs/ganache/using

## 使い方

ganache-cliコマンド実行するだけでよい、デフォルトのポートは8545

```
ganache-cli
```

アカウント一つだけ作る場合

```
ganache-cli -a 1
```

各種オプションを使用した例

```
ganache-cli -p 8545 --networkId 50 --db ./0x_testrpc_snapshot -m "concert load couple harbor equip island argue ramp clarify fence smart topic"
```

## tips 

`Note`: -m オプションなどを利用すると、一意のアカウントを作ることができる。

----

`Note`: Google Analyticsとの連携もできる

----

`Note`: The first time you launch Ganache, you will be asked if you want to allow Google Analytics tracking. While optional, turning this on will help the development team gain more insight into how Ganache is used. This tracking is totally anonymous, and no account data or private keys will ever be shared. 

----

## link

* https://github.com/trufflesuite/ganache-cli
* https://truffleframework.com/docs/ganache/using
* https://www.npmjs.com/package/ethereumjs-testrpc