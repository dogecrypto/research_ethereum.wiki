## 概要

Ethereum Client、昔はethereumjs-testrpcという名前だったっぽい。

Ethereumのローカル開発環境としてかなり便利

* https://github.com/trufflesuite/ganache-cli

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

## link


* https://www.npmjs.com/package/ethereumjs-testrpc