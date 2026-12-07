# Events

BeastTokens exposes public events through `btapi`.

Currency-aware events implement:

```text
BTCurrencyEvent
```

Use:

```java
String currencyId = event.getCurrencyId();
BTTransactionReason reason = event.getTransactionReason();
```

## Transaction Events

Examples:

```text
BTTransactionBuyEvent
BTTransactionSellEvent
BTPreTransactionShopEvent
BTokenRedeemEvent
```

## Drop Events

Examples:

```text
BTRewardDropEvent
BTMobTokenDropEvent
BTPreMobTokenDropEvent
BTMiningDropEvent
BTPreMiningDropEvent
BTFarmingTokenDropEvent
BTPreFarmingTokenDropEvent
BTFishingTokenDropEvent
BTPreFishingTokenDropEvent
BTMythicMobDropEvent
BTPreMythicMobDropEvent
BTPlayerTokenDropEvent
BTPrePlayerTokenDropEvent
```

## Transaction Reasons

Common reasons:

```text
ADMIN_ADD
ADMIN_REMOVE
ADMIN_SET
ADMIN_ADD_ALL
PAY
WITHDRAW
REDEEM
SHOP_BUY
SHOP_SELL
DROP
MIGRATION
IMPORT
PROXY_SYNC
SIGN
EXTERNAL
UNKNOWN
```
