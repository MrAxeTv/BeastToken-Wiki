# Storage Types

BeastTokens supports multiple storage providers.

## Storage Precedence

Every currency chooses its provider through
`Currencies/<CurrencyId>/setting.yml -> Settings.Type`:

- An explicit value such as `File`, `MySQL`, or `SQLite` overrides
  `config.yml -> Options.Storage.Type` for that currency.
- `Default` (and the legacy aliases `Global`, `Config`, and `Inherit`) uses the
  global `Options.Storage.Type` value.
- BeastTokens preserves explicit per-currency values across startup and reload.

For example, this configuration makes the `Tokens` currency use File storage
even though the global default is MySQL:

```yml
# config.yml
Options:
  Storage:
    Type: MySQL

# Currencies/Tokens/setting.yml
Settings:
  Type: File
```

Change `Currencies/Tokens/setting.yml -> Settings.Type` to `Default` when
`Tokens` should follow the global MySQL selection instead. A provider change
takes effect after a BeastTokens reload or server restart; it does not by
itself copy balances between unrelated storage backends.

## File

Stores balances in player YAML files.

Best for:

- One server.
- Simple setups.
- Testing.

```yml
Settings:
  Type: File
```

### Legacy Single-Currency Player Files

Older BeastTokens versions stored the default balance and spent total at the root of each player file:

```yml
Tokens: 1250
TotalSpent: 300
```

The current per-currency paths are:

```yml
Currencies:
  Tokens:
    Balance: 1250
    TotalSpent: 300
LegacyDataConverted: true
```

When the built-in `Tokens` currency uses File storage, BeastTokens performs a one-time asynchronous audit of UUID-named files under `plugins/BeastTokens/Players/`. It also checks an existing file synchronously whenever BeastTokens opens it through `PlayerYaml`. This covers joins, plugin reloads, offline balance commands, API access, and other offline player-file operations, so a file missed by an earlier bulk scan is repaired before current-format data can be written.

Migration behavior:

- Missing `LegacyDataConverted` or `LegacyDataConverted: false` means the file still needs to be checked.
- `Currencies.Tokens.Tokens` is checked before the older root `Tokens` key and is copied to `Currencies.Tokens.Balance` only when the current balance path is absent or invalid.
- `Currencies.Tokens.Spent` is checked before the older root `TotalSpent` key and is copied to `Currencies.Tokens.TotalSpent` only when the current spent path is absent or invalid.
- Valid current-format values always win. If a current destination is explicitly invalid, a valid legacy source may repair it; otherwise that player file fails closed and remains unchanged.
- A pre-existing `LegacyDataConverted: true` is rechecked when a current destination is missing and a matching legacy source still exists. This repairs flags written by an incomplete older conversion.
- The old keys are retained for recovery inspection. A successful check and any copied values are saved together with `LegacyDataConverted: true`.
- Negative legacy amounts use File storage's normal zero floor. Non-numeric or out-of-range values fail safely and are not marked complete.
- Malformed YAML is never treated as an empty player file. BeastTokens leaves the original bytes unchanged, disables writes through that `PlayerYaml` instance, logs the problem, and retries after the file is repaired and loaded again.
- While a player file is unavailable, its File balance reports zero and balance mutations, paid shop/sign transactions, payments and player-drop transfers involving that player, token-note redemption, and BeastWithdraw note creation are blocked. The player receives a warning on join or rejected operation and must reconnect after the YAML is repaired.
- Migration, normal player saves, spent-total saves, leaderboard reads, and offline shop-data cleanup share a per-file lock. Player YAML saves are written to a temporary file before replacement. If a completely serialized temporary file cannot replace the destination, BeastTokens retains it as a recovery snapshot, logs its exact path, and makes the wallet unavailable instead of continuing with unsaved mutations. That snapshot is detected again after reconnect or reload; an administrator must inspect/restore or remove the logged recovery file before the wallet can write again.
- Offline balance edits use one locked read-modify-write operation. Online asynchronous saves serialize a main-thread snapshot and write snapshots in version order, so an older queued save cannot replace a newer one.
- Newly created player files start with `LegacyDataConverted: true`.

The first per-player audit uses `Currencies/Tokens/.legacy-player-data-converted-v2` only to avoid rescanning every offline file on every startup. The per-player boolean remains authoritative for join recovery and manual scans.

Preview or retry every UUID player file manually with:

```text
/bta currency migrateLegacy Tokens preview
/bta currency migrateLegacy Tokens confirm
```

`preview` does not write. `confirm` runs asynchronously and must be issued from the server console with no players online. Reload and disable wait for an active bulk migration to finish. The File form does not accept MySQL source table arguments or `merge-missing`.

## MySQL

Stores balances in MySQL or MariaDB. Use this for server networks.

```yml
Settings:
  Type: MySQL
```

Global fallback connection:

```text
config.yml -> Options.MySQL
```

The global balance and spent-statistics table bases are:

```text
config.yml -> Options.MySQL.TableName
config.yml -> Options.MySQL.SpentTableName
```

Per-currency override:

```text
Currencies/<CurrencyId>/setting.yml -> Mysql
```

Unless that currency overrides `Mysql.TableName` or `Mysql.SpentTableName`, BeastTokens appends `-<CurrencyId>` to the configured global table bases. With the default configuration, the `Tokens` currency therefore uses:

```text
BeastTokens-Tokens
BeastTokensStats-Tokens
```

### Automatic Legacy MySQL Tokens Migration

When the default `Tokens` currency first starts with MySQL storage, BeastTokens checks for data left by the older single-currency format:

- The legacy balance source is `config.yml -> Options.MySQL.TableName`.
- The legacy spent-statistics source is `config.yml -> Options.MySQL.SpentTableName`. Historical installations fall back to `BeastTokensStats` when no configured stats source is available.
- Destination tables always come from the current `Currencies/Tokens/setting.yml -> Mysql` settings. They cannot be redirected by a migration command.
- BeastTokens does not overwrite a populated destination table.
- BeastTokens first fences each source by renaming it with `-Old`, then copies from that stable archive and verifies UUID, name, amount, and last-seen data. For example, `BeastTokens` becomes `BeastTokens-Old`.
- If copying or verification fails, BeastTokens rolls back destination writes and restores the original legacy table names when possible. A small `BeastTokensLegacyMigrations` journal lets the next startup safely resume if the database or server stopped between those phases. BeastTokens validates that an existing journal has the required schema, unique migration key, and InnoDB transaction support before using it.
- A pre-existing `-Old` table without a matching incomplete journal entry is left untouched. Select it explicitly with the manual command if it is the intended source.
- New destination tables use InnoDB. A pre-existing non-InnoDB destination is blocked rather than migrated without transaction rollback protection.

The configured source names matter. A server that previously used a custom `Options.MySQL.TableName` or `Options.MySQL.SpentTableName` is migrated from those names instead of assuming the defaults.

The configured database user needs the normal BeastTokens table privileges plus permission to rename the legacy tables (`SELECT`, `INSERT`, `UPDATE`, `CREATE`, `ALTER`, and `DROP`); `merge-missing` also needs `CREATE TEMPORARY TABLES` for its exact missing-UUID selection. See MySQL's [`RENAME TABLE`](https://dev.mysql.com/doc/refman/8.0/en/rename-table.html) privilege requirements. [MariaDB versions older than 10.6.1](https://mariadb.com/docs/server/reference/sql-statements/data-definition/rename-table#atomic-rename-table) did not make a multi-table rename crash-atomic; BeastTokens journals both tables so it can recover a partially completed rename, but taking a database backup before upgrading is still recommended.

{% hint style="warning" %}
Take a database backup first. Run a manual migration from the server console with no players online. For a multi-server network, stop every other backend that uses these tables before migrating. Start one updated backend to complete and verify the migration, then update and start the remaining backends. Do not let old and new plugin versions write to the database concurrently. Read-only `preview` remains safe to run in-game.
{% endhint %}

### Manual MySQL Recovery Or Custom Legacy Tables

Use the migration command when automatic discovery cannot find a renamed or custom legacy table:

```text
/bta currency migrateLegacy <currency_id> [<legacy_balance_table|-> <legacy_stats_table|->] [preview|confirm|merge-missing]
```

Modes:

- `preview` is the default, safe inspection mode. It reports the resolved sources, configured currency destinations, row counts, and conflicts without writing, even when a disabled currency's destination tables have not been created yet.
- `confirm` performs the verified migration, but refuses to continue when a destination is already populated and would conflict.
- `merge-missing` preserves every existing destination row and copies only UUIDs that are absent from the destination.

Supply both source table names to recover from custom legacy names. Use `-` for either source when only balances or only spent statistics should be handled:

```text
/bta currency migrateLegacy Tokens CustomTokens CustomTokenStats preview
/bta currency migrateLegacy Tokens CustomTokens CustomTokenStats
/bta currency migrateLegacy Tokens CustomTokens - confirm
/bta currency migrateLegacy Tokens - BeastTokensStats merge-missing
```

The command never accepts destination table names. Review or change the selected currency's `Mysql.TableName` and `Mysql.SpentTableName` settings before running it.

Automatic migration runs before the default MySQL currency is exposed to the plugin. A large first migration can therefore extend that one startup; the console reports when it is waiting for migration.

After a successful manual migration, BeastTokens keeps that currency write-blocked until the requested restart or plugin reload is complete. Running the migration command again does not clear this safety block.

`/bta convertData MySQL <currency_id>` also performs the configured legacy-table check before it copies converted balances into the MySQL destination. Reload and disable wait for that storage operation to finish instead of closing its SQL pool mid-migration.

## SQLite

Stores balances in a local SQLite database file.

```yml
Settings:
  Type: SQLite
```

Global fallback:

```text
config.yml -> Options.SQLite
```

SQLite JDBC is supplied by the required BeastLib plugin in its original
`org.sqlite` namespace. BeastLib uses a driver already provided by the server
when available and otherwise loads its managed driver dynamically. BeastTokens
does not package a second SQLite driver.

## TokenEnchant

Uses TokenEnchant's token balance as the currency provider:

```yml
Settings:
  Type: TokenEnchant
```

TokenEnchant must be installed and available when the currency loads.

## EXP

Uses the player's Minecraft experience as a currency:

```yml
Settings:
  Type: EXP
```

## Vault

Uses the economy provider registered through Vault. BeastTokens reads,
deposits, and withdraws through that provider while still exposing the balance
as a normal BeastTokens currency to shops, placeholders, and commands.

For shop prices alone, use the [Vault shop hook](../hooks/vault-and-external-currencies.md)
with `Prices.Vault` and `config.yml -> Options.Vault.Enabled`. This does not
create a currency file or command. Existing or manually configured Vault
currencies remain supported, for example:

```yml
ID: Money
Settings:
  Enabled: true
  Type: Vault
  CurrencySymbol: "$"
  Prefix: "$"
  DisplayName: "Money"
Messages:
  Shop:
    PriceFormat: "%symbol%%amount%"
    BalancePriceFormat: "%symbol%%balance%"
```

A Vault-backed currency can be referenced under `Buy.Prices.Money` and
`Sell.Prices.Money`, including alongside Tokens, Gems, or Shards. Vault and
an economy provider must both be installed for balance changes. Without them,
the manager is unavailable/read-only so shop prices cannot fall back
to another currency.

`Settings.Type: VAULT` reads the active Vault economy; it does not store a native
Money balance. The optional `Options.Vault.Economy.Enabled` provider instead
requires an enabled File, MySQL, or SQLite currency selected by
`Options.Vault.Economy.Currency`. It never creates the target currency or
imports balances from an external provider automatically.

## External

External currencies read their current value from `Settings.PlaceHolderHook` and
can write through a command bridge. A PlaceholderAPI value in `PlaceHolderHook`
requires PlaceholderAPI and the expansion/provider that owns that placeholder.
If `SetBalanceCommand` is blank, the currency is read-only for operations that
need to change the balance.

```yml
Settings:
  Type: External
  PlaceHolderHook: "%externaleco_balance%"
  External:
    SetBalanceCommand: "externaleco set %player% %amount_raw%"
```

## Default

Generated currencies use `Default` to inherit the current global storage type:

```yml
Settings:
  Type: Default
```

## Balance Top Coverage

Every enabled currency receives its own cached balance-top snapshot. The
provider selected above determines which accounts a refresh can enumerate:

| Effective provider | Balance-top source |
| --- | --- |
| `File` | Every valid UUID-named player YAML file: UUID, stored name, and that currency's balance path. Recovery quarantine is indexed in O(N) and rechecked before publication; malformed or quarantined files are logged and skipped under the normal per-file lock. |
| `MySQL` | Every UUID, name, and balance row in that currency's concrete balance table. There is no fixed 1,000-row leaderboard cap, and the query has a 5-second timeout. |
| `SQLite` | Every UUID, name, and balance row in that currency's concrete balance table, with a 5-second query timeout. |
| `TokenEnchant` | Entries exposed by TokenEnchant's authoritative `getBalanceTop` cache, read on the dedicated balance-top worker. BeastTokens does not recalculate that cache. |
| `VAULT`, `EXP`, `EXTERNAL` | Loaded online players only. Their generic APIs do not provide a safe way to enumerate every offline account. |
| Unavailable provider | No persisted rows; the snapshot normally stays empty until the provider is restored. |

For sources with an online overlay, currently loaded values override persisted
rows by UUID. All File/MySQL/SQLite and TokenEnchant source reads, merging, and
sorting run on the dedicated balance-top worker. The applicable loaded-online
Bukkit/provider overlay is spread across ticks with a cooperative
two-millisecond primary-thread target checked between player records. One
third-party provider call must finish and can exceed that target. TokenEnchant
skips the overlay, so BeastTokens does not enumerate online players or issue
per-player TokenEnchant balance reads on the primary thread.
Any capture or systemic source failure keeps the previous completed snapshot.
Source loops honor interruption, and shutdown interrupts the worker before
storage closes. Commands and placeholders never perform these scans or sorts
themselves. Refresh-all completes one currency per cycle while remaining
currencies stay deduplicated in the queue. Timing is configured under
`config.yml -> Options.BalanceTop`; see
[Plugin Configuration](../getting-started/configuration.md#balance-top-cache).
