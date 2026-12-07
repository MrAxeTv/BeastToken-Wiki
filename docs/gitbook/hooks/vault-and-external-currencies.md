# Vault And External Currencies

## Vault

Use the optional shop hook named `Vault` to charge the server's existing
economy, such as EssentialsX, on its own or alongside a BeastTokens currency.
It creates no currency folder and registers no `/Vault` command. Find
`Options.Vault` near the end of `Options` in the bundled `config.yml`:

```yml
Options:
  Vault:
    Enabled: true
    CurrencySymbol: "$"
    DisplayName: "Vault"
    Economy:
      Enabled: false
      Currency: Money
      ForceProvider: false
```

`Options.Vault.Enabled` defaults to `true`. The nested `Economy` section is a
separate option for supplying an economy provider. Its `Enabled` and
`ForceProvider` settings default to `false`.
These options are independent: the optional economy provider can serve other
plugins while BeastTokens' Vault shop hook is disabled.
Use `Mode: ALL` to require both a native currency and Vault money:

```yml
Buy:
  Prices:
    Tokens: 100
    Vault: 2500
  PriceSelection:
    Mode: ALL
```

This example charges 100 Tokens plus $2,500 from the active Vault economy.
Remove the `Tokens` entry to charge only Vault money.

This path checks the Vault balance through the normal price engine before the
reward is delivered and includes the price in events, lore, and checkout data.
With the default symbol, Vault prices display as `$2,500`.
`Options.Vault.CurrencySymbol` controls the symbol and prefix;
`Options.Vault.DisplayName` controls the name shown in hook messages. Other currencies in the same multi-price
item retain their own symbols and names. `Shop.Currency: Vault`, item
`Currency: Vault`, and `Buy.Currency`/`Sell.Currency: Vault` also select the
hook for ordinary `Price` values.

Shops whose primary `Shop.Currency` is Vault are visible through native
currency shop commands and lists, including `/token shop`, even when the
currency filter is `DEFAULT_ONLY` or `CURRENCY_USAGE`. This exception lets
players open hook shops without a `/Vault` command; normal shop permissions
still apply. A shop alias such as `Shop.Aliases: [servermarket]` can also open
the shop with `/servermarket`.

The bundled `Adventurers_Emporium.yml` contains a Vault purchase. The bundled
`Master_Merchant_Lab.yml` contains a `Vault + Shards` ALL-mode purchase. Open
these through their normal shop commands or shop menu; the hook does not add
`/Vault shop` or generate `/Money`.

If the hook is disabled, Vault is absent, or no usable economy provider is
available, Vault payments are blocked. They never charge Tokens, Gems, Shards,
or the currency used to open the shop instead. Apply config changes with
`/bta reload`.

### Use BeastTokens As The Economy Provider

BeastTokens can expose one existing native currency through Vault. Vault itself
must be installed. If you need a new currency, create it explicitly:

```text
/bta currency create Money
```

Edit `Currencies/Money/setting.yml`, keeping its other settings:

```yml
ID: Money
Settings:
  Enabled: true
  Type: File
  DecimalAmount: true
  CurrencySymbol: "$"
  Prefix: "$"
  DisplayName: "Money"
  Format: "%symbol%%amount%"
Messages:
  Shop:
    PriceFormat: "%symbol%%amount%"
    BalancePriceFormat: "%symbol%%balance%"
```

`MySQL` and `SQLite` are also supported. `Default` works when the inherited
storage is one of those native providers. Then set
`Options.Vault.Economy.Enabled: true` and select your currency ID under
`Options.Vault.Economy.Currency`.
`Settings.DecimalAmount: true` lets the wallet accept fractional money amounts.

The configured currency must exist, be enabled, and have available native
storage. Vault, EXP, TokenEnchant, and EXTERNAL currencies cannot back this
provider. With `ForceProvider: false`, BeastTokens is the fallback when no
external economy is available. Its own provider is removed when disabled or
when the plugin reloads or shuts down.

This manually created Money currency is a normal BeastTokens currency with
`/Money`, settings, storage, and placeholders. Enabling the provider alone
does not create Money or a second balance store. Another existing native
currency can be selected with `Options.Vault.Economy.Currency`.

MySQL-backed providers accept up to eight fractional digits. Amounts beyond the
storage precision or configured balance limit are rejected before mutation.

For integrations using this provider, all world-specific Vault overloads use
the same currency wallet; banks are unsupported. Call it on the server's main
thread with ready native player data. Async or unloaded-wallet mutations
fail. Reads can return `0` when data is unavailable because Vault's balance
read API has no failure result; do not treat that value as proof that an
unavailable account is empty.

### Prioritize BeastTokens With EssentialsX Installed

Use a BeastTokens server build that supports `ForceProvider` and install Vault
on the backend. `ForceProvider: true` registers BeastTokens at Bukkit's highest
service priority even when EssentialsX also provides an economy. The existing
`Dollars` currency must be enabled and use native storage. To share `Dollars`
across servers, configure it to use MySQL in `Currencies/Dollars/setting.yml`.
Set these values in `config.yml`:

```yml
Options:
  Vault:
    Economy:
      Enabled: true
      Currency: Dollars
      ForceProvider: true
```

Vault consumers use the provider selected by Bukkit's service registry. When
BeastTokens is selected, Vault purchases and deposits use `Dollars`. If another
provider also registers at the highest priority, check which provider Vault
reports. If the selected currency is unavailable at startup, the external economy
can still serve Vault. EssentialsX can continue to provide its other features
and keeps its own stored balances.

Fully restart the backend and run `/vault-info` to verify that `Economy` reports
BeastTokens. Some shop plugins keep the provider they found at startup. With
ShopGUI+ set to use Vault, make a small purchase and check the `Dollars` balance.
If Vault still shows EssentialsX, check that the server build supports the
setting and that the selected currency's storage is available at startup.

For a shared balance, select the same currency ID and MySQL database and table
on each backend. An online purchase updates the local balance immediately. Other
servers can read the new balance after the normal MySQL save, usually on autosave
or when the player leaves or changes servers. See [Shared MySQL Storage](../proxy-sync/overview.md#shared-mysql-storage).

### Existing Money Currency Files

Older releases generated `Currencies/Money/setting.yml` with
`Settings.Type: VAULT`. Existing files and their `Prices.Money` references
remain supported. They use the active Vault provider's balance. To create a
native wallet, set up a native currency and migrate the balances separately.

That legacy Vault currency cannot back the optional BeastTokens economy
provider. Use a separate native currency if Money already exists as a Vault
alias. Changing a storage type does not import balances from EssentialsX or
another provider. Custom currency files are preserved.

To migrate existing EssentialsX balances into a native currency, use
`/bta currency transfer EssentialsX Tokens preview` and then confirm from the
console during maintenance. Replace `Tokens` with your target currency ID. The
transfer reads saved EssentialsX accounts and preserves the source and populated
destinations. See [Transfer Balances Between Currencies](../commands/admin-commands.md#transfer-balances-between-currencies).

`Vault` is reserved for the shop hook. New native currencies must use another
ID. An existing currency folder named Vault is preserved, but `Prices.Vault`
selects the hook and BeastTokens does not register a `/Vault` currency command.

### Vault Checkout Example

<figure><img src="../assets/images/vault-money-price.png" alt="Adventurer's Emporium buy order quoting $2,500 through Vault"></figure>

### Provider detected by Vault but unavailable to BeastTokens

VaultAPI is a server-provided API and must not be shaded into
`BeastTokens.jar`. The Maven dependency uses `provided` scope so BeastTokens and
Vault resolve the same `net.milkbowl.vault.economy.Economy` class. If a custom
build embeds `net/milkbowl/vault/**`, Bukkit's service registry can contain a
working EssentialsX provider while BeastTokens receives `null` because the two
plugins are using different class identities.

Verify a packaged jar with:

```text
jar tf BeastTokens.jar | findstr net/milkbowl/vault
```

Correct output is empty.

Vault also exposes direct action syntax:

```yml
Commands:
  - "[WITHDRAW_MONEY] 100"
  - "[DEPOSIT_MONEY] 50"
```

{% hint style="warning" %}
`[WITHDRAW_MONEY]` is a side effect, not a validated shop price. It does not
pre-check the balance, inspect the Vault withdrawal result, abort delivery, or
roll back another shop transaction. Keep fixed money actions
`AmountLocked: true`, and use `Prices.Vault` whenever payment
must control whether checkout succeeds.
{% endhint %}

## External Currency Provider

External currencies read their current value through `Settings.PlaceHolderHook`
and can write the final value through a command bridge. Install PlaceholderAPI
and the expansion/provider that owns the configured balance placeholder.

```yml
Settings:
  Type: External
  PlaceHolderHook: "%externaleco_balance%"
  External:
    SetBalanceCommand: "externaleco set %player% %amount_raw%"
```

Supported placeholders in `SetBalanceCommand` include:

```text
%player%
%uuid%
%amount%
%amount_raw%
%amount_formatted%
%balance%
%balance_raw%
%balance_formatted%
%old_balance%
%change_amount%
%currency_id%
%currency_name%
%currency_display_name%
%symbol%
```

If `SetBalanceCommand` is blank, the external currency is read-only for operations that need to change balance.

`PlaceHolderHook` is evaluated for the target player. If PlaceholderAPI is not
available, a PlaceholderAPI identifier remains unresolved and cannot provide a
usable external balance.
