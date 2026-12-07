# Currencies

Each currency has its own folder:

```text
plugins/BeastTokens/Currencies/<CurrencyId>/setting.yml
```

Fresh installations create three currency configurations:

```text
Tokens
Gems
Shards
```

`Tokens` remains the default currency and default runtime manager. `Gems` and
`Shards` are enabled example economies with their own `/Gems` and `/Shards`
commands, settings, balances, Drops folders, notes, placeholders, storage
tables, and leaderboards. Their generated settings use
`Settings.ShopList.FilterMode: CURRENCY_USAGE`, so `/Gems shops` and
`/Shards shops` include bundled shops containing active Gems or Shards item
prices even when the shop's primary `Shop.Currency` is Tokens.

The optional [Vault shop hook](../hooks/vault-and-external-currencies.md) uses
`Prices.Vault` and `config.yml -> Options.Vault.Enabled`. It charges the active
server economy without creating a currency folder or `/Vault` command. If no
provider is available, its payments remain blocked. No Money currency is
created automatically.

For servers without another economy provider, create a native currency such
as Money and select it under `Options.Vault.Economy.Currency`, then enable
`Options.Vault.Economy.Enabled`. The selected currency must use File, MySQL,
or SQLite storage. A manually created Money currency has the usual `/Money`
command. Existing Money files with `Settings.Type: VAULT` remain external
economy aliases and are not converted or imported automatically.

The three configurations are installed only when the `plugins/BeastTokens/Currencies` directory
is first created. Existing installations are not backfilled automatically, and
deleting only the `Gems` or `Shards` folder does not make it return on
every restart.

## Root Command Aliases

Manage a currency's root command aliases in its own file:

```yml
ID: Tokens
Settings:
  Aliases: [tokens, btoken, btokens]
```

The built-in Tokens currency keeps the legacy singular `/token` command.
Therefore `tokens` is a real alias and provides `/tokens`. Other currencies use
their ID as the primary command, such as `/Gems`; listing that same ID under
`Settings.Aliases` is safe but redundant and is not registered twice.

`Vault` is reserved for the shop hook and cannot be used to create a new
native currency. Existing Vault currency files are preserved, but shop
references to Vault select the hook and no `/Vault` currency command is added.

`config.yml -> Options.Aliases.Player` supplies the initial Tokens aliases only
when `Currencies/Tokens/setting.yml` is first generated. After that file exists,
edit `Settings.Aliases` in the currency file and run
`/BeastTokensAdmin reload`.

## Main Settings

| Path | Description |
| --- | --- |
| `ID` | Currency id. Usually matches the folder name. |
| `Settings.Enabled` | Enables or disables the currency. |
| `Settings.Type` | Storage provider. Explicit values override `Options.Storage.Type`; `Default` inherits it. |
| `Settings.CurrencySymbol` | Symbol shown in amount formats. |
| `Settings.Format` | External display format. |
| `Settings.Prefix` | Prefix used in messages and item text. |
| `Settings.DisplayName` | User-facing currency name. |
| `Settings.Aliases` | Extra root command aliases. The Tokens ID may be used here to provide `/tokens` alongside legacy `/token`. |
| `Settings.SubCommands` | Optional command-word overrides for this currency. |
| `Settings.StartingAmount` | Balance for new accounts. |
| `Settings.MaxAmount` | Maximum balance. |
| `Settings.DecimalAmount` | Allows decimals when true. |
| `Settings.BalanceFormat` | Number format. |
| `Settings.MinimumPayAmount` | Minimum amount for pay command. |
| `Settings.DefaultShop` | Optional default shop for this currency. |

## Example

```yml
ID: Gems
Settings:
  Enabled: true
  Type: File
  CurrencySymbol: "*"
  Prefix: "&8[&bGems&8]&r"
  DisplayName: "Gems"
  Aliases: [gem, crystal]
  StartingAmount: 0
  MaxAmount: 1000000
  DecimalAmount: false
  BalanceFormat: "#,###"
  MinimumPayAmount: 1
```

## Creating More Currencies

Use the admin currency command or copy an existing currency folder and change the id, display name, symbol, aliases, storage, and drops.

After editing currencies, reload:

```text
/BeastTokensAdmin reload
```

## Web Economy Manager

<figure><img src="../assets/images/04-economy-manager.png" alt="BeastTokens Economy Manager"></figure>

*The Economy Manager provides an economy selector and structured controls for identity, storage, balance rules, commands, shops, and drops.*
