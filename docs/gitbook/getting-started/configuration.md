# Plugin Configuration

The main config file controls global behavior. Currency-specific settings live in each currency folder.

## Main Config

Path:

```text
plugins/BeastTokens/config.yml
```

Important sections:

| Section | What it controls |
| --- | --- |
| `Options.Storage.Type` | Fallback for currencies using `Settings.Type: Default` or no type. Explicit currency types take precedence. Supports `File`, `MySQL`, and `SQLite`. |
| `Options.Language.Settings.File` | Server-wide language file, for example `en-US.yml` or `hr.yml`; selected bundled files are extracted to `Lang/` when missing. |
| `Options.MySQL` | Global MySQL connection fallback. |
| `Options.SQLite` | Local SQLite database file settings. |
| `Options.ProxySync` | Cross-server sync socket settings. |
| `Options.AutoSave` | Automatic save interval and console message. |
| `Options.BalanceTop` | Per-currency balance leaderboard refresh interval and optional join/command refresh requests. |
| `Options.Drops.Enabled` | Global drop switch; defaults to `true`. Set to `false` to disable all six drop types, related hooks, runtime tasks, and block tracking for every currency. |
| `Options.Drops.BlockTracking.Enabled` | Global block-tracking switch; defaults to `true`. While global drops are enabled, set to `false` to disable placed-block and piston tracking for every currency without disabling mining or farming rewards. |
| `Options.Administration` | startup validation, debug categories, transaction audit, rate limits, and web editor. |
| `Options.Aliases.Player` | Initial aliases copied into the Tokens currency when its `setting.yml` is first generated. Existing aliases are managed in each currency's `Settings.Aliases`. |
| `Options.SubCommands` | Command aliases inside each currency command. |
| `Options.Vault.Enabled` | Optional shop price integration with the active server economy, such as EssentialsX, using `Prices.Vault` or `Shop.Currency: Vault`; defaults to `true`. Creates no currency folder or command. |
| `Options.Vault.CurrencySymbol` | Symbol and prefix for the shop hook; defaults to `$`. |
| `Options.Vault.DisplayName` | Hook name used in messages; defaults to `Vault`. |
| `Options.Vault.Economy.Enabled` | Exposes an existing native BeastTokens currency through Vault. Defaults to `false`. |
| `Options.Vault.Economy.Currency` | Existing enabled File/MySQL/SQLite currency backing the optional economy provider; defaults to `Money`. Does not create that currency. |
| `Options.Vault.Economy.ForceProvider` | Registers the selected economy at highest priority alongside external providers. Defaults to `false` so BeastTokens serves as the fallback. |
| `Sign` | Token shop sign text. |

The `Options.Vault` section is near the end of `Options` in the bundled
`config.yml`. Enable the shop hook when a price should also charge the active
Vault economy. For example, this item requires both 100 Tokens and $2,500:

```yml
Buy:
  Prices:
    Tokens: 100
    Vault: 2500
  PriceSelection:
    Mode: ALL
```

Remove the `Tokens` entry to charge only Vault money. The nested
`Options.Vault.Economy` settings are for supplying an economy to other plugins.
Use `ForceProvider: true` when you want BeastTokens to take priority while
EssentialsX remains installed. See [Vault setup](../hooks/vault-and-external-currencies.md).

## Server Language

Choose a bundled language in the main `config.yml`:

```yml
Options:
  Language:
    Settings:
      File: "hr.yml"
      ForceLanguage: false
```

This example selects Croatian. Run `/bta reload` or restart the server to apply
the choice. If the selected bundled file is missing from
`plugins/BeastTokens/Lang/`, BeastTokens extracts it when loading that language.
The selected language is shared by the server. `ForceLanguage` remains reserved
for future per-player support; it does not select a language from each player's
client locale.

The original `en-US.yml` remains the default. The 49 additional language files
keep the original YAML structure, keys, lists, placeholders, formatting tokens,
and `ConfigVersion: 2.9`. They are machine-assisted translations; review local
wording before using them for your community. `lol-US.yml` is an intentional
LOLCAT novelty translation.

Use these exact filenames, with hyphens in regional ids:

| Language | File |
| --- | --- |
| Arabic | `ar.yml` |
| Basque | `eu.yml` |
| Bosnian | `bs.yml` |
| Bulgarian | `bg.yml` |
| Catalan | `ca.yml` |
| Chinese (Simplified) | `zh.yml` |
| Chinese (Traditional, Hong Kong) | `zh-HK.yml` |
| Chinese (Traditional, Taiwan) | `zh-TW.yml` |
| Croatian | `hr.yml` |
| Czech | `cs.yml` |
| Danish | `da.yml` |
| Dutch | `nl.yml` |
| English | `en.yml` |
| English (United Kingdom) | `en-GB.yml` |
| English (United States; original default) | `en-US.yml` |
| Estonian | `et.yml` |
| Filipino | `fil-PH.yml` |
| Finnish | `fi.yml` |
| French | `fr.yml` |
| German | `de.yml` |
| Greek | `el.yml` |
| Hebrew | `he.yml` |
| Hindi | `hi-IN.yml` |
| Hungarian | `hu.yml` |
| Icelandic | `is-IS.yml` |
| Irish | `ga-IE.yml` |
| Italian | `it.yml` |
| Japanese | `ja.yml` |
| Korean | `ko.yml` |
| Latvian | `lv-LV.yml` |
| Lithuanian | `lt.yml` |
| LOLCAT (novelty) | `lol-US.yml` |
| Manx | `gv-IM.yml` |
| Mongolian | `mn-MN.yml` |
| Norwegian | `no.yml` |
| Polish | `pl.yml` |
| Portuguese | `pt.yml` |
| Portuguese (Brazil) | `pt-BR.yml` |
| Romanian | `ro.yml` |
| Russian | `ru.yml` |
| Serbian (Cyrillic) | `sr.yml` |
| Serbian (Latin) | `sr-CS.yml` |
| Sinhala | `si-LK.yml` |
| Slovak | `sk.yml` |
| Spanish | `es.yml` |
| Swedish | `sv.yml` |
| Thai | `th.yml` |
| Turkish | `tr.yml` |
| Ukrainian | `uk.yml` |
| Vietnamese | `vi.yml` |

Per-currency message overrides still take precedence over the selected global
language; see [Currency Messages](../currencies/messages.md).

## Storage

For one server, use file storage first:

```yml
Options:
  Storage:
    Type: File
```

For a network, use MySQL for currencies that need shared balances:

```yml
Options:
  Storage:
    Type: MySQL
  MySQL:
    Host: localhost
    Port: 3306
    Database: DataName
    User: UserName
    Password: "replace-with-your-database-password"
```

For local database storage without MySQL, use SQLite:

```yml
Options:
  Storage:
    Type: SQLite
  SQLite:
    File: "data.db"
```

These global examples affect currencies whose `Settings.Type` is `Default`.
Set an explicit provider in a currency's `setting.yml` when it needs a
different backend.

## Unicode on Older Servers

Raw Unicode and emoji in the main config, currency settings, language files,
boosters, drops, and shop/menu YAML are preserved when loaded. On servers whose older YAML parser cannot
accept supplementary characters directly, BeastTokens saves them as Unicode
escapes, for example `"\U0001F48E"` for `"💎"`. These escapes load back to the
same character; modern parsers keep their normal Unicode output. No extra
configuration option is needed.

Affected older parsers also save strings with YAML quoting that preserves their
text type, backslashes, and embedded quotes. This applies to normal file saves
and in-game/web shop editing.

Existing files are parsed before their configuration update or default merging,
including the main config and `Currencies/<CurrencyId>/setting.yml`. A malformed
original file is reported and left unchanged. Fix the YAML syntax and reload
after correcting it.

## Global Drops

To disable all drops for every currency, set this in the main `config.yml` and
run `/bta reload` or restart the server:

```yml
Options:
  Drops:
    Enabled: false
    BlockTracking:
      Enabled: true
```

`Options.Drops.Enabled` defaults to `true`. Setting it to `false` disables
Player, Mobs, Mining, Farming, Fishing, and MythicMobs drops, their related
hooks and runtime tasks, and block tracking. Existing block markers and tracked
earning-limit totals are preserved. Re-enable it to use each currency's
`Settings.TokenDrops.<Type>.Enabled` settings in its `setting.yml` again.

## Global Block Tracking

To disable block tracking for every currency, set this in the main `config.yml`
and run `/bta reload` or restart the server:

```yml
Options:
  Drops:
    Enabled: true
    BlockTracking:
      Enabled: false
```

This overrides `Options.BlockTracking.Enabled` and
`Options.BlockTracking.TrackPiston` in every currency's `Drops/mining.yml`
and prevents tracker initialization. While `Options.Drops.Enabled` is `true`,
mining and farming rewards remain enabled
according to their own settings, so placed and piston-moved blocks can earn
rewards while tracking is off. Stored block markers are preserved. Set the
global value back to `true` and reload to apply each currency's tracking
settings again. See [Mining Drops](../drops/drop-types.md#mining-drops).

The old main `Options.BlockTracking.Enabled` setting migrates to
`Options.Drops.BlockTracking.Enabled` if the new value has not been explicitly
configured. An explicit value at the new path wins. The per-currency mining
configuration paths remain unchanged.

## Balance Top Cache

Every enabled currency has one immutable balance-top snapshot. Its rows retain
the player UUID, last known name, and balance needed for position and rank
lookups. All File, SQL, and TokenEnchant source loading plus sorting run on one
dedicated balance-top worker away from the primary server thread. Loaded-online
values are captured across ticks where an online overlay applies, with a
cooperative two-millisecond primary-thread target checked between player
records. One third-party Vault or External provider call cannot be preempted
safely, so that individual call can exceed the target. TokenEnchant instead
uses the entries exposed by its authoritative `getBalanceTop` cache on the
worker; BeastTokens does not recalculate that cache or issue per-online-player
TokenEnchant reads on the primary thread. Placeholder requests and balance-top
commands only read the last completed snapshot; they
do not scan player files, query an entire SQL table, call a top provider, or
sort the leaderboard while a menu or command is being rendered.

For sources with an online overlay, currently loaded values replace persisted
rows by UUID, so a renamed player is not duplicated and a live decrease is not
hidden by an older stored value. The completed snapshot covers every valid
source row rather than only a fixed top-N window. Rows are ordered by amount
descending, case-insensitive name, then UUID.

```yml
Options:
  BalanceTop:
    Update: 300
    UpdateOnJoin: false
    UpdateOnCommand: true
```

`Update` is the regular refresh interval in seconds. Balance-top values can be
up to one interval behind the underlying balances. A shorter interval improves
freshness but performs the full applicable source read more often, so larger
player datasets should normally keep a longer interval. `UpdateOnJoin` requests
an additional scheduled refresh for every enabled currency after that player's
balances finish loading.
`UpdateOnCommand` requests one only for the currency whose balance-top command
was used, but that command continues to display the previous completed snapshot
instead of waiting for the new one.

Overlapping requests are coalesced so only one currency refresh cycle is active.
Refresh-all captures, loads, and publishes one currency per cycle; repeated and
new currency ids remain deduplicated in the queue for following cycles. This
also reduces the age of online values before each currency is published. While
a refresh is running, readers continue using the previous immutable snapshot.
A failed refresh also preserves that snapshot. On
initial startup, `top_player` and `top_balance` position placeholders return the
configured `PlaceHolder.Loading` text only while the currency's first snapshot
has an active or queued rebuild; otherwise they return
`PlaceHolder.Unavailable`. A position with no entry in a completed snapshot
returns `PlaceHolder.NoData`. `top_index` returns `0` while the player is not
ranked or the snapshot is not ready, and `PlaceHolder.PlayerRequired` without a
player context. Configure these messages in the active `Lang/<language>.yml`;
see [Request Responses](../placeholders.md#request-responses).
Reload replaces the currency caches, and disable
cancels their scheduled work before storage is closed.

An exception or provider linkage failure while capturing any loaded player
rejects that currency's candidate snapshot, so an online-only Vault, EXP, or
External leaderboard cannot be replaced by a partial result. Long File and
provider loops honor interruption. MySQL and SQLite leaderboard queries have a
5-second query timeout, and shutdown interrupts the worker immediately before
currency storage closes.

Snapshot coverage depends on the currency provider:

| Currency type | Players included in a completed snapshot |
| --- | --- |
| `File` | UUID, stored name, and balance from persisted player YAML, with currently loaded balances overlaid. |
| `MySQL` | UUID, name, and balance rows from that currency's MySQL table, with currently loaded balances overlaid. |
| `SQLite` | UUID, name, and balance rows from that currency's SQLite table, with currently loaded balances overlaid. |
| `TokenEnchant` | Entries exposed by TokenEnchant's authoritative `getBalanceTop` cache, read on the dedicated worker. No loaded-online overlay or per-online-player primary-thread TokenEnchant calls are made. |
| `VAULT`, `EXP`, `EXTERNAL` | Currently loaded online players only, captured safely during refresh; these generic providers cannot enumerate every offline account. |
| Unavailable storage | No persisted rows are read. Only a safely exposed loaded value could be included, so the snapshot normally remains empty until the provider is restored. |

## Web Editor

The web editor is disabled by default. Configure it before exposing it to other machines.

```yml
Options:
  Administration:
    WebEditor:
      Enabled: false
      Ip: "127.0.0.1"
      Port: 8761
      Username: "admin"
      Password: ""
```

Keep `Ip: "127.0.0.1"` unless you understand the security impact. Set a strong password before using a public address.

## Web Interface

<figure><img src="../assets/images/02-web-interface-dashboard.png" alt="BeastTokens web interface with Plugin Settings open"></figure>

The screenshot uses example database connection values.

*The optional web editor provides structured plugin settings while retaining raw YAML access for advanced changes.*
