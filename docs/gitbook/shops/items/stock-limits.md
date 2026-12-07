# Stock Limits

Stock limits control how much of an item can be bought or sold.

## Buy Stock

```yml
Buy:
  Price: 80
  StockLimit:
    Type: SERVER
    MaxAmount: 512
    RestoreOnSell: true
    AutoRestock:
      Timer: 30m
```

## Sell Stock

```yml
Sell:
  Price: 18
  StockLimit:
    Type: SERVER
    MaxAmount: 1024
    RestoreOnBuy: true
    AutoRestock:
      Timer: 1h
```

## Types

| Type | Behavior |
| --- | --- |
| `SERVER` | One shared counter for the shop item. With MySQL, all servers share it. |
| `PLAYER` | Separate counter per player UUID. With MySQL, it follows the player across the network. |

## Restore Options

| Option | Description |
| --- | --- |
| `Buy.StockLimit.RestoreOnSell` | Selling restores used buy stock. |
| `Sell.StockLimit.RestoreOnBuy` | Buying restores used sell stock. |

## Auto Restock

Supported timer examples:

```text
30s
15m
2h
1d 6h
```

## Storage

Global path:

```text
shop-settings.yml -> Options.StockLimits.Storage.Type
```

Supported storage:

```text
File
Mysql
SQLite
```

MySQL and SQLite use table settings:

```yml
Options:
  StockLimits:
    Storage:
      Type: Mysql
      Mysql:
        TableName: "BeastTokensShopStockLimits"
```

## Sync

When MySQL storage is enabled and ProxySync is enabled, stock updates are sent to other Spigot servers immediately. Polling still recovers missed updates.

```yml
Options:
  StockLimits:
    Sync:
      ProxySync: true
      RefreshSeconds: 30
```

## Stock Display

The Mythic Apple shows the remaining global stock directly in its tooltip.

<figure><img src="../../assets/images/stock-limit-item.png" alt="Mythic Apple tooltip showing 12 of 12 items remaining in global stock"></figure>
