# Java API

The public API is in the `btapi` module.

The standalone source and developer downloads are published in
[BeastTokensAPI](https://github.com/MrAxeTv/BeastTokensAPI). Download
`BeastTokensAPI-4.3.17.jar` from the
[4.3.17 release](https://github.com/MrAxeTv/BeastTokensAPI/releases/tag/4.3.17).
The release also provides API sources, Javadocs and SHA-256 checksums.

This JAR is a compile-time dependency. The full BeastTokens plugin supplies the
implementation on the server; do not put the API JAR in `plugins/` or shade its
classes into an integration. Use Maven `provided` or Gradle `compileOnly` and
declare `depend: [BeastTokens]` in your integration's `plugin.yml` (or use
`softdepend` with optional hook loading). See the public repository's README for
local Maven installation and complete examples. GitHub Releases is a download
location, not a Maven repository.

The public build preserves `me.mraxetv.beasttokens:btapi:4.3.17` and the existing
Java package names. Integrations upgrading from the old 3.x API should recompile
against this version and review the changed event signatures; current examples
target BeastTokens 4.3.17. The API is built separately from the paid plugin and
does not include its implementation or private repository history.

Important classes:

```text
me.mraxetv.beasttokens.api.BeastTokensAPI
me.mraxetv.beasttokens.api.handlers.BTTokensManager
me.mraxetv.beasttokens.api.events.BTTransactionReason
me.mraxetv.beasttokens.api.StorageType
me.mraxetv.beasttokens.api.StockType
me.mraxetv.beasttokens.api.ShopTimerType
```

## Get The API

```java
BeastTokens api = BeastTokensAPI.getInstance();
```

## Get A Currency Manager

Default manager:

```java
BTTokensManager tokens = BeastTokensAPI.getTokensManager();
```

Specific currency:

```java
BTTokensManager gems = BeastTokensAPI.getTokensManager("Gems");
```

The reserved ID `Vault` returns the shop hook manager, including its unavailable
state when the hook is disabled or has no economy provider. It does not create
a native wallet or command. Shop transaction events can report `Vault` in their
currency/price fields. The legacy API still falls back to the default wallet for
other unknown IDs, so validate native currency IDs before using them.

## Balance Example

```java
Player player = ...;
BTTokensManager tokens = BeastTokensAPI.getTokensManager("Tokens");

double balance = tokens.getTokens(player);
tokens.addTokens(player, 100.0, BTTransactionReason.EXTERNAL);
```

## Optional Vault Economy Provider

`Options.Vault.Economy` can expose an existing native BeastTokens currency
through Vault. `ForceProvider` opts into highest-priority registration alongside
external economies. See [provider setup](../hooks/vault-and-external-currencies.md#use-beasttokens-as-the-economy-provider).
World-specific Vault methods share one wallet, and bank operations are
unsupported. Calls require the server's main thread and ready native player
data. Async or unloaded-wallet mutations return failure. Balance reads can
return `0` when unavailable because the Vault read API cannot report an error.
MySQL-backed providers accept up to eight fractional digits; unsupported
precision is rejected before changing the wallet.

## Checked Online Trading Capability

Use this optional capability when an integration must know whether a complete
online debit or credit happened. It is backward compatible: older implementations
return an empty map. The map keys preserve the exact native currency ID, and an
unknown ID never substitutes another wallet.

```java
Map<String, BTTradingCurrency> currencies = BeastTokensAPI.getTradingCurrencies();
BTTradingCurrency tokens = currencies.get("Tokens");
if (tokens != null && tokens.isReady(player)) {
    BigDecimal balance = tokens.balance(player);
    BTBalanceChangeResult result = tokens.withdraw(player, new BigDecimal("25"), UUID.randomUUID());
    // SUCCESS confirms the complete immediate cache delta; REJECTED has no accepted mutation.
    // UNKNOWN requires reconciliation. Do not retry or refund an unknown effect blindly.
}
```

`BTTradingCurrency` is in `me.mraxetv.beasttokens.api.handlers`. It exposes the
display name, symbol, amount format, exact maximum, precision, stable wallet
identity and online readiness. Decimal scale is `0` for integer wallets, `8` for
decimal MySQL wallets, and `-1` when File/SQLite has no fixed storage scale. The
existing double mutation bridge still rejects an amount that cannot round-trip
exactly through that bridge. Integrations may choose a stricter offered scale.

Only enabled writable native File, MySQL and SQLite wallets are exposed. Vault,
EXP, TokenEnchant and external aliases need their own provider adapter, avoiding
duplicate backing-wallet offers. Calls require the ordinary server thread and
loaded online writable data. Unloaded calls reject immediately without queued
legacy mutations or synchronous SQL. Old adapters become unavailable after their
manager is replaced or the plugin disables.

Fresh balance, recipient maximum and precision checks precede each debit/credit.
An unchanged synchronous rejected mutation reports `REJECTED`; a partial delta
or an exception after attempting the mutation reports `UNKNOWN`. The result
contains before/after evidence where available. It confirms the immediate cache,
not a durable database receipt or an atomic transaction with another plugin.
Operation UUIDs are correlation IDs and do not provide durable idempotency.
Use a journal and preserve uncertain operations for staff reconciliation.

## Shared Amount Display

The full BeastTokens runtime provides `Utils.formatNumber(double)` and
`Utils.formatNumber(BigDecimal)` in `me.mraxetv.beasttokens.utils`. Both follow
the default currency's `Settings.BalanceFormat` and use the existing synchronized
formatter. The BigDecimal overload avoids converting exact input through double.

```java
String price = Utils.formatNumber(new BigDecimal("2000.512"));
// With ###,##0.##: 2,000.51
```

Use this after BeastTokens has enabled and initialized its currency settings.
This core utility is available to extensions compiled against the matching full
plugin; it is not included in the API-only JAR. Keep the original numeric value
for payments and validation: the returned string is for display only.

## Maven Note

The `btapi` module compiles against `org.spigotmc:spigot-api`, because it only needs Bukkit API classes such as `Player`, `OfflinePlayer`, and `ItemStack`.
