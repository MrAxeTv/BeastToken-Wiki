# Permissions

## Admin Root

```text
BeastTokens.Admin
```

The root admin permission grants registered administration children such as extension listing, transaction lookup, diagnostics, backups, validation, shop editor, shop web, debug, and balance edit commands.

## Admin Permissions

| Permission | Description |
| --- | --- |
| `BeastTokens.Admin.Set` | Set player balances. |
| `BeastTokens.Admin.Add` | Add balance to one player. |
| `BeastTokens.Admin.AddAll` | Add balance to online players. |
| `BeastTokens.Admin.Remove` | Remove balance from one player. |
| `BeastTokens.Admin.Reload` | Reload BeastTokens. |
| `BeastTokens.Admin.Version` | View version. |
| `BeastTokens.Admin.Extensions` | List loaded and failed extensions with `/bta extensions`. Defaults to operators and is included under `BeastTokens.Admin`. |
| `BeastTokens.Admin.BlockInfo` | Use block info helper. |
| `BeastTokens.Admin.TokenNote` | Give native note items. |
| `BeastTokens.Admin.TopBalance` | Request a cached balance-top refresh for every enabled currency. |
| `BeastTokens.Admin.UpdateBoosters` | Immediately invalidate one or all online players' resolved drop-booster snapshots. |
| `BeastTokens.Admin.ForceOpenShop` | Force open a shop for a player. |
| `BeastTokens.Admin.ShopManager` | Use shop manager commands. |
| `BeastTokens.Admin.ShopEditor` | Use in-game shop editor actions. |
| `BeastTokens.Admin.ShopWeb` | Control the web shop editor. |
| `BeastTokens.Admin.ConvertData` | Convert data or create account entries. |
| `BeastTokens.Admin.ImportData` | Import player data. |
| `BeastTokens.Admin.ImportShops` | Import shops. |
| `BeastTokens.Admin.Debug` | Control debug settings. |
| `BeastTokens.Admin.DropEarningLimits` | Edit tracked drop earning amounts. |
| `BeastTokens.Admin.Currency` | Use all currency admin subcommands, including legacy migration. |
| `BeastTokens.Admin.Currency.MigrateLegacy` | Grant only the legacy File/MySQL migration subcommand without the broader currency-admin permission. |
| `BeastTokens.Admin.Placeholders` | Use in-game placeholder reference. |
| `BeastTokens.Admin.Transactions` | View transaction audit records. |
| `BeastTokens.Admin.Diagnostics` | View diagnostics. |
| `BeastTokens.Admin.Backup` | Create, inspect, and restore backups. |
| `BeastTokens.Admin.Validate` | Run validation. |

## Player Permissions

| Permission | Description |
| --- | --- |
| `BeastTokens.Balance` | View own balance. |
| `BeastTokens.Balance.Others` | View another player's balance. |
| `BeastTokens.Pay` | Pay another player. |
| `BeastTokens.Withdraw` | Use the withdraw command through BeastWithdraw. |
| `BeastTokens.Shop` | Open shops and shop list. |
| `BeastTokens.BalanceTop` | View balance top. |
| `BeastTokens.SpentTop` | View spent top. |
| `BeastTokens.Shop.<ShopName>` | Use a specific direct shop command or shop permission. |
| `BeastTokens.Sign.Create` | Create shop signs. |
| `BeastTokens.Sign.Use` | Use shop signs. |

## Per-Currency Permissions

Use these when you want a player to access one currency but not another:

```text
BeastTokens.Currency.<CurrencyId>.<Action>
BeastTokens.Currency.<CurrencyId>.*
BeastTokens.Currency.*.<Action>
BeastTokens.Currency.*.*
```

Actions include:

```text
Balance
BalanceOthers
Pay
Withdraw
Shop
ShopList
BalanceTop
SpentTop
```

Examples:

```text
BeastTokens.Currency.Tokens.Pay
BeastTokens.Currency.Gems.Shop
BeastTokens.Currency.Tokens.*
BeastTokens.Currency.*.Balance
```

## Drop Permissions

Drop permissions can be used per drop type and per configured target.

Examples:

```text
BeastTokens.Drops.Mobs.ZOMBIE
BeastTokens.Drops.Mobs.*
BeastTokens.Drops.Mining.DIAMOND_ORE
BeastTokens.Drops.Farming.CARROTS
BeastTokens.Drops.Fishing.PUFFERFISH
BeastTokens.Drops.MythicMobs.ExampleMob
BeastTokens.Drops.EarningLimits.Vip
```

## Booster Permissions

Booster nodes are generated from `boosters.yml` and resolved into one snapshot
per player for every drop type and currency. The default cache window is 20
ticks and is configurable at `Performance.PermissionCacheTicks`. LuckPerms
permission/context updates and `/bta updateBoosters` invalidate the affected
snapshot immediately; other permission providers use the bounded cache window.
Assign the exact node positively to the intended group or player; OP status, a
broad `*` permission, or an exact node set to `false` does not activate the
booster. Eligibility does not use `hasPermission` fallback behavior.

```text
BeastTokens.<DropType>.ChancePercentageBooster.<BoosterId>
BeastTokens.<DropType>.ChanceMultiplierBooster.<BoosterId>
BeastTokens.<DropType>.PercentageBooster.<BoosterId>
BeastTokens.<DropType>.MultiplierBooster.<BoosterId>
```

See [Drop Boosters](drops/boosters.md) for configuration and priority behavior.
