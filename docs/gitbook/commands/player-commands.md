# Player Commands

BeastTokens uses one command per currency. The built-in Tokens currency keeps
the legacy singular command and also registers its plural currency ID as an
alias:

```text
/token
/tokens
```

Fresh installations also include `Gems` and `Shards`, which register:

```text
/Gems
/Shards
```

The optional Vault shop hook adds no `/Vault` or `/Money` command. A Money
currency created manually, or retained from an older installation, has its
normal `/Money` command. Its storage setting determines which balance it uses.

## Subcommands

Subcommand names are configurable in:

```text
config.yml -> Options.SubCommands
Currencies/<CurrencyId>/setting.yml -> Settings.SubCommands
```

Default command forms:

| Command | Permission | Description |
| --- | --- | --- |
| `/<currency>` | depends on `MainCmdBalance` | Shows help or balance depending on currency settings. |
| `/<currency> help` | none | Shows currency help. |
| `/<currency> balance` | `BeastTokens.Balance` | Shows your balance. |
| `/<currency> balance <player>` | `BeastTokens.Balance.Others` | Shows another player's balance. |
| `/<currency> pay <player> <amount>` | `BeastTokens.Pay` | Pays another online player. |
| `/<currency> withdraw ...` | `BeastTokens.Withdraw` | Uses BeastWithdraw when installed. |
| `/<currency> shop [shop]` | `BeastTokens.Shop` | Opens the default shop or a named shop. |
| `/<currency> shops` | `BeastTokens.Shop` | Opens the shop list menu or sends a chat list. |
| `/<currency> top [page]` | `BeastTokens.BalanceTop` | Shows balance top. |
| `/<currency> topspent [page]` | `BeastTokens.SpentTop` | Shows spent top. |

`/<currency> top` reads that currency's last completed balance-top snapshot; it
does not scan storage or sort every player while the command is being shown. If
`Options.BalanceTop.UpdateOnCommand` is enabled, using the command requests a
scheduled refresh. The current invocation still displays the previous
snapshot, and overlapping refresh requests are coalesced.

The generated Gems and Shards currencies use
`Settings.ShopList.FilterMode: CURRENCY_USAGE`. Their `shops` menus therefore
include a shop when its primary currency matches or any loaded buy/sell price
uses that currency. An explicit per-currency filter remains untouched.

Shops with primary `Shop.Currency: Vault` are visible through native currency
shop commands and lists regardless of the currency filter, because the Vault
hook has no player command. Normal shop permissions still apply.

## Per-Currency Permissions

Legacy permissions still work. You can also use per-currency permissions:

```text
BeastTokens.Currency.Tokens.Balance
BeastTokens.Currency.Gems.Pay
BeastTokens.Currency.Tokens.*
BeastTokens.Currency.*.Shop
BeastTokens.Currency.*.*
```
