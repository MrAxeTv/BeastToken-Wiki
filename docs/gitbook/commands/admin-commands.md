# Admin Commands

Admin command aliases come from:

```text
config.yml -> Options.Aliases.Admin
```

Default aliases include:

```text
/beasttokenadmin
/bta
/beasttokensadmin
/beasttokens
```

## Balance Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/bta set <player> <amount> [currency] [-s]` | `BeastTokens.Admin.Set` | Sets a player's balance. |
| `/bta add <player> <amount> [currency] [-s]` | `BeastTokens.Admin.Add` | Adds balance to a player. |
| `/bta give <player> <amount> [currency] [-s]` | `BeastTokens.Admin.Add` | Alias for add. |
| `/bta addall <amount> [currency] [-s]` | `BeastTokens.Admin.AddAll` | Adds balance to all online players. |
| `/bta remove <player> <amount> [currency] [-s]` | `BeastTokens.Admin.Remove` | Removes balance from a player. |
| `/bta balance <player> [currency]` | `BeastTokens.Balance.Others` | Checks another player's balance. |

## Currency And Data Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/bta currency ...` | `BeastTokens.Admin.Currency` | Currency administration. |
| `/bta currency create <currency_id>` | `BeastTokens.Admin.Currency.Create` | Creates a currency from the template and reloads the plugin. |
| `/bta currency migrateLegacy <currency_id> ...` | `BeastTokens.Admin.Currency.MigrateLegacy` | Previews or runs legacy File player-data or MySQL table migration. |
| `/bta currency transfer <EssentialsX\|source_currency> <target_currency> [preview\|confirm]` | `BeastTokens.Admin.Currency.Transfer` | Copies saved balances to an empty destination wallet for each account. |
| `/bta createCurrency ...` | `BeastTokens.Admin.CreateCurrency` | Legacy currency creation permission supported by the currency command. |
| `/bta convertData ...` | `BeastTokens.Admin.ConvertData` | Converts stored data. |
| `/bta importData TokenManager [currency_id]` | `BeastTokens.Admin.ImportData` | Imports TokenManager balances into a writable MySQL currency. |
| `/bta importData ElementalGems <currency_id>` | `BeastTokens.Admin.ImportData` | Imports ElementalGems balances into a writable currency. |
| `/bta importShops ...` | `BeastTokens.Admin.ImportShops` | Imports shops. |
| `/bta createAccount ...` | `BeastTokens.Admin.ConvertData` | Creates an account entry. |

For the optional BeastTokens Vault economy provider, create a native currency
with `/bta currency create Money`, configure its File/MySQL/SQLite storage,
and select it under `Options.Vault.Economy.Currency`. Enabling the provider
does not create Money automatically. Existing Money with
`Settings.Type: VAULT` is an external-economy alias and cannot back that provider. See
[Vault setup](../hooks/vault-and-external-currencies.md).

### Transfer Balances Between Currencies

Use the currency transfer command for a one-time migration. The destination
must be an enabled, writable File, MySQL, or SQLite currency. The source can be
another enabled native currency or saved EssentialsX player balances.

```text
/bta currency transfer EssentialsX Tokens preview
/bta currency transfer EssentialsX Tokens confirm
/bta currency transfer Gems Tokens preview
```

`preview` is the default. It counts eligible balances, populated destinations,
zero source balances and incompatible amounts. `confirm` copies positive
balances by player UUID at a 1:1 rate into missing or zero destination balances.
It preserves nonzero destination balances and all source balances. Confirm
stops before copying if an eligible amount is negative, exceeds the configured
maximum or cannot be stored exactly. For fractional money, enable
`Settings.DecimalAmount` in the destination's `setting.yml` and preview again.

EssentialsX must be installed so BeastTokens can locate its saved userdata.
The import includes offline accounts and reads EssentialsX's own data even if
the server currently uses another Vault economy. Let EssentialsX finish saving
after players leave before confirming. Data stored by other Vault providers
requires a separate importer.

Run confirmation from the server console with no players online. Stop other
backends that share the source or destination storage and pause other balance
changes during the migration. The local server rejects logins while balances
are being written. If a File migration stops partway through, rerun it during
the same maintenance window so already copied positive balances are preserved.
Treat the command as a one-time import. Running it after a player spends their
imported balance back to zero can copy that source balance again.

### Legacy File Player-Data Migration

Old single-currency File installations used root `Tokens` and `TotalSpent` keys in `Players/<uuid>.yml`. Current File storage uses `Currencies.Tokens.Balance` and `Currencies.Tokens.TotalSpent`.

Eligible files are checked automatically during the first per-player audit and again whenever an existing player YAML is opened through the normal player-data wrapper, including joins and offline balance edits. A successful check writes root `LegacyDataConverted: true`. Valid current-format values are preserved; legacy values fill missing destinations and may repair explicitly invalid destinations. A stale true marker is repaired when a destination is missing or invalid but recoverable legacy data remains.

Malformed YAML and invalid legacy amounts are reported as failures and are never replaced with a blank or partially converted file. Player-file migration and normal saves use the same per-file lock, and reload or disable waits for an active bulk scan.

Use the same currency migration command to inspect or retry all UUID player files:

```text
/bta currency migrateLegacy Tokens preview
/bta currency migrateLegacy Tokens confirm
```

- `preview` is the default and performs no writes.
- `confirm` runs the bulk File scan asynchronously and requires no players online.
- File migration is limited to the built-in `Tokens` currency when its effective storage is File: either explicit `Settings.Type: File`, or `Settings.Type: Default` with global File storage.
- MySQL table arguments and `merge-missing` are not accepted for File storage.

{% hint style="warning" %}
Back up `plugins/BeastTokens/Players/` before manual recovery. Run `confirm` from the server console with no players online. Files that fail validation remain unchanged and will be retried after their YAML or amount is corrected.
{% endhint %}

### Legacy MySQL Currency Migration

The default `Tokens` currency automatically checks the legacy balance and spent-statistics tables during its first MySQL startup. Legacy sources are read from `config.yml -> Options.MySQL.TableName` and `Options.MySQL.SpentTableName`; historical stats installations fall back to `BeastTokensStats`. BeastTokens fences each source as `-Old`, copies and verifies the stable archive, and restores the old name if the operation fails. It will not overwrite a conflicting populated destination.

Use the command when the legacy tables had different names or when automatic migration could not safely continue:

```text
/bta currency migrateLegacy <currency_id> [<legacy_balance_table|-> <legacy_stats_table|->] [preview|confirm|merge-missing]
```

- `preview` is the default and safe mode. It performs no writes.
- `confirm` migrates and verifies the selected sources, but refuses a conflicting populated destination.
- `merge-missing` keeps all destination records unchanged and adds only source UUIDs that do not already exist there.
- `-` skips that source, allowing a balance-only or stats-only migration.
- Destination balance and stats tables are always resolved from the selected currency's current `Mysql.TableName` and `Mysql.SpentTableName` settings.

Examples:

```text
/bta currency migrateLegacy Tokens preview
/bta currency migrateLegacy Tokens
/bta currency migrateLegacy Tokens LegacyTokens LegacyTokenStats preview
/bta currency migrateLegacy Tokens LegacyTokens - confirm
/bta currency migrateLegacy Tokens - BeastTokensStats merge-missing
```

{% hint style="warning" %}
Take a database backup first. Run `confirm` and `merge-missing` from the server console with no players online. On a multi-server network, stop every other backend that shares the database, then run and verify the migration from one updated backend before starting the others. Never migrate while an older BeastTokens version can still write to the legacy tables. Read-only `preview` remains safe to run in-game.
{% endhint %}

Converting a currency into MySQL runs the same configured legacy-table check before importing the converted balances. BeastTokens also keeps reload and disable from closing the SQL manager while that conversion or a manual migration is active.

### Balance Imports

`ImportData TokenManager` accepts an optional target currency id. Without one, it uses the default currency, which must be a writable MySQL currency. `ImportData ElementalGems` accepts the selected writable currency.

Both balance imports require the current server to have no players online. This prevents an already loaded balance cache from saving over newly imported database values. Keep other backends that share the destination in maintenance as well.

## Shop And Item Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/bta shopManager ...` | `BeastTokens.Admin.ShopManager` | Shop management command. |
| `/bta forceOpenShop <player> <shop>` | `BeastTokens.Admin.ForceOpenShop` | Opens a shop for a player. |
| `/bta itemdb` | `BeastTokens.Admin.ItemDB` | Item database helper. |
| `/bta itemNBTSetter` | `BeastTokens.Admin.ItemNBTSetter` | Item NBT helper. |
| `/bta blockinfo` | `BeastTokens.Admin.BlockInfo` | Shows block information. |

## Notes And Drops

| Command | Permission | Description |
| --- | --- | --- |
| `/bta giveNote <player|*> <amount> [currency] [stack]` | `BeastTokens.Admin.TokenNote` | Gives native BeastTokens note items. |
| `/bta giveTokenCard ...` | `BeastTokens.Admin.TokenNote` | Legacy alias. |
| `/bta giveTokenNote ...` | `BeastTokens.Admin.TokenNote` | Legacy alias. |
| `/bta DropEarningLimits reset <player> [target] [profile]` | `BeastTokens.Admin.DropEarningLimits` | Resets tracked earned drop amounts. |
| `/bta DropEarningLimits set <player> <amount> [target] [profile]` | `BeastTokens.Admin.DropEarningLimits` | Sets tracked earned drop amounts. |

Drop earning limit targets:

```text
all
global
mobs
mining
farming
fishing
mythicmobs
```

## Administration

| Command | Permission | Description |
| --- | --- | --- |
| `/bta reload` | `BeastTokens.Admin.Reload` | Reloads plugin configuration. |
| `/bta updateTopBalance` | `BeastTokens.Admin.TopBalance` | Requests a coalesced refresh of every enabled currency's balance-top snapshot. The command returns immediately while readers keep the previous snapshots. |
| `/bta updateBoosters <player\|*>` | `BeastTokens.Admin.UpdateBoosters` | Immediately invalidates resolved drop boosters; values rebuild lazily on the next drop. |
| `/bta version` | `BeastTokens.Admin.Version` | Shows plugin version. |
| `/bta extensions` | `BeastTokens.Admin.Extensions` | Lists loaded extensions in green and failed loads in red. |
| `/bta debug ...` | `BeastTokens.Admin.Debug` | Controls debug output. |
| `/bta placeholders [category] [page]` | `BeastTokens.Admin.Placeholders` | Shows categorized examples, including standard/raw/short balance-top amounts and built-in language balance formats. |
| `/bta administration transactions ...` | `BeastTokens.Admin.Transactions` | Reads recent transaction audit records. |
| `/bta administration diagnostics ...` | `BeastTokens.Admin.Diagnostics` | Shows runtime and database diagnostics. |
| `/bta administration backup ...` | `BeastTokens.Admin.Backup` | Creates, inspects, or restores backups. |
| `/bta administration validate` | `BeastTokens.Admin.Validate` | Runs validation. |
| `/bta administration shopWeb ...` | `BeastTokens.Admin.ShopWeb` | Controls the web shop editor. |

### Loaded Extensions

Use `/bta extensions` in-game or from the console. `/bta extension` and
`/bta extensions list` are aliases. The permission is
`BeastTokens.Admin.Extensions`, granted to operators by default and included
under `BeastTokens.Admin`.

Each entry shows the extension name and version when available:

- Green `LOADED` means the extension completed its startup callback.
- Red `FAILED` means the loader could not start it. The entry includes the
  JAR filename and a short reason; check the console for the full error.

Configure the messages in `Lang/<language>.yml`, under `Staff.Extensions`:
`Usage`, `Header`, `Empty`, `Unavailable`, `Loaded`, `Failed`, and `Hint`.
All 50 bundled language resources include English defaults for these new
messages. Existing custom language files use the English fallback when a
message is missing.

For example, these templates keep loaded names green and failed names red:

```yml
Staff:
  Extensions:
    Loaded: "&8- &a%name% &7v%version% &8[%file%] &aLOADED"
    Failed: "&8- &c%name% &7v%version% &8[%file%] &cFAILED &7- %reason%"
```

Local message tokens are `%loaded%`, `%failed%`, `%name%`, `%version%`,
`%file%`, and `%reason%`; see the repo-root `Placeholder.yml` for their
values and scope. Extension metadata color codes are stripped before insertion
so the templates control status colors.

The list is a snapshot of the loader's recorded attempts. It does not rescan
the folder, load new JARs, or reload extensions. Restart after adding or
replacing JARs. Installing this command requires the updated main BeastTokens
JAR and a restart, even if the addon is already installed.

`LOADED` does not guarantee that a third-party integration is ready. For
AxMinions, also check the console for `[AxMinionsExtension] Hooked into
AxMinions` and `upgrade menus ready.`
