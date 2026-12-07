# Currency Messages

Currency messages can be overridden per currency.

Global language file:

```text
plugins/BeastTokens/Lang/<locale>.yml
```

Select the server-wide language with `config.yml -> Options.Language.Settings.File`,
for example `hr.yml` for Croatian, then run `/bta reload` or restart. A missing
selected bundled language file is extracted into `Lang/`. The original
`en-US.yml` remains the default; 49 translated files use the same YAML structure
and version `2.8`. See [Server Language](../getting-started/configuration.md#server-language)
for the complete filename list and regional variants.

Per-currency overrides:

```text
plugins/BeastTokens/Currencies/<CurrencyId>/setting.yml -> Messages
```

## Example

```yml
Messages:
  Player:
    Balance: "%currency_prefix% &eYou have &b%symbol%%balance% &e%currency_name%!"
  Help:
    - "&6&m==============[&r&f %currency_name% &eHelp &6&m]============="
    - "&b/%currency_command% %currency_subcommand_balance% &8: &7Check balance"
```

Use per-currency messages when Tokens and Gems should have different text.

## Balance Formats Without PlaceholderAPI

Balance placeholders inside BeastTokens language and currency-message contexts
are resolved by BeastTokens itself. PlaceholderAPI is not required:

| Placeholder | Value |
| --- | --- |
| `%balance%` | Configured/grouped balance. |
| `%balance_raw%` | Ungrouped raw balance. |
| `%balance_formatted%` | Abbreviated short balance, such as `1.5k` with the bundled suffixes. |
| `%balance_short%` | Alias of `%balance_formatted%`. |
| `%balance_formated%` | Legacy misspelled alias retained for compatibility. |

For example:

```yml
Player:
  Balance: "%currency_prefix% &eNormal: &b%balance% &7| &eRaw: &b%balance_raw% &7| &eShort: &b%balance_formatted%"
BalTop:
  BalPlayer: "&f%pcount%. &7%player%, %balance_formatted%"
```

The bare names use the active message currency. A player-facing BeastTokens
message can also select an enabled currency explicitly:

```text
%beasttokens_gems_balance%
%beasttokens_gems_balance_raw%
%beasttokens_gems_balance_formatted%
```

These placeholders require a context where BeastTokens knows the player or the
explicit command/leaderboard amount. A generic console message cannot infer a
live player balance. `Shop.BalancePriceFormat` is a specialized per-price
formatter and supports `%balance%` plus `%balance_raw%`; abbreviated variants
belong in the normal player, command, leaderboard, or menu message contexts.
PlaceholderAPI remains necessary when another plugin resolves BeastTokens
values, and when an `External` currency reads a PlaceholderAPI value through
`Settings.PlaceHolderHook`.

## Plugin Prefix And Currency Prefix

`%prefix%` resolves the root `Prefix` from the selected language file. Use it
for normal BeastTokens notifications such as completed shop transactions.

`%currency_prefix%` resolves `Settings.Prefix` from the active currency. It is
intended for currency-branded messages such as balances, notes, and read-only
currency errors. For a native Money currency or an existing Vault-backed
Money currency this can intentionally be `$`.

The bundled completion messages therefore use the plugin prefix:

```yml
Shop:
  CheckOut: "%prefix% &eYou have bought: ..."
  SellConfirmation: "%prefix% &eYou have sold ..."
```

The same paths can be overridden for one currency in its `setting.yml`:

```yml
Messages:
  Shop:
    CheckOut: "%prefix% &aMoney purchase completed for %removed_prices%!"
    SellConfirmation: "%prefix% &aMoney sale completed for %received_prices%!"
```

Freshly generated currency files contain these as commented examples. If a
file already has `Messages.Shop` with `PriceFormat` and `BalancePriceFormat`,
add completion overrides inside that same section to avoid duplicate YAML
keys. The Vault shop hook has no currency settings file; configure the hook
in `config.yml -> Options.Vault`. Its `CurrencySymbol` supplies the hook symbol
and prefix, while `DisplayName` supplies its name in messages.

The fully discounted buy label can also be overridden per currency:

```yml
Messages:
  Shop:
    FreePriceFormat: "&aFree"
```

Use `%symbol%0 %currency_name%` there when one currency should show numeric zero
instead. If no per-currency value exists, BeastTokens uses the selected language
file's `Shop.FreePriceFormat` value.

Existing files containing the exact former bundled defaults are migrated. A
customized completion message is preserved, including an intentional
`%currency_prefix%` choice.

## Unavailable File Player Data

If a File-backed player YAML cannot be parsed or its legacy data cannot be
converted safely, BeastTokens uses this global language path:

```yml
Player:
  CurrencyDataUnavailable: "%currency_prefix% &c%currency_name% data is unavailable for %player%. Repair that player's YAML file, then have them reconnect."
```

`%player%` is the affected player's name. Normal currency placeholders such as
`%currency_name%` and `%currency_prefix%` are also available. The same path can
be customized for one currency under
`Currencies/<CurrencyId>/setting.yml -> Messages.Player.CurrencyDataUnavailable`.

The message is shown to an affected player on join and when an operation such
as a payment or token-note redemption is rejected. BeastTokens leaves the
unreadable YAML unchanged and blocks that wallet's mutations until the file is
repaired and the player reconnects.
