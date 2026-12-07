# PlaceholderAPI

Install PlaceholderAPI if you want BeastTokens placeholders in other plugins or
if an `External` currency reads a provider value through
`Settings.PlaceHolderHook`.

PlaceholderAPI is not required for built-in placeholders inside BeastTokens
language, command, and menu messages. BeastTokens resolves `%balance%`,
`%balance_raw%`, and `%balance_formatted%` itself; see
[Currency Messages](../currencies/messages.md#balance-formats-without-placeholderapi).

BeastTokens registers the identifier:

```text
beasttokens
```

Example:

```text
%beasttokens_tokens_balance%
```

For an external currency, `PlaceHolderHook` must contain the balance placeholder
from its PlaceholderAPI expansion/provider, for example:

```yml
Settings:
  Type: External
  PlaceHolderHook: "%externaleco_balance%"
```

Use the [Placeholders](../placeholders.md) page for the full public placeholder list.

## Errors and Loading

Public requests distinguish invalid syntax from data that is still loading.
Unknown placeholder names, unknown or disabled currencies, malformed or
non-positive top positions, invalid drop selectors, and invalid shop ids return
`PlaceHolder.Invalid`. For example, `%beasttokens_tokens_balnce%` and the obsolete
`%beasttokens_balance%` are invalid; use `%beasttokens_tokens_balance%` for the
Tokens balance.

The active `Lang/<language>.yml` controls these responses. The bundled
`Lang/en-US.yml` includes these keys:

```yml
PlaceHolder:
  Invalid: "&cInvalid BeastTokens placeholder: %placeholder%"
  PlayerRequired: "&cPlayer required"
  Unavailable: "&cData unavailable"
  NoData: "&7No data"
```

In `PlaceHolder.Invalid`, `%placeholder%` becomes the full requested PlaceholderAPI
string, including its percent signs. This token is local to the error message.

A valid request that needs a player returns `PlaceHolder.PlayerRequired` when
the caller supplies no player context. Valid wallet requests use the existing
`PlaceHolder.Loading` text only while the wallet is actively loading; an unloaded
wallet with no active load returns `PlaceHolder.Unavailable`.

Before the first balance-top snapshot, position-based requests use
`PlaceHolder.Loading` only while a rebuild is active or queued; otherwise they
return `PlaceHolder.Unavailable`. Missing positions in a published snapshot,
missing spent-top rows, and unknown offline player names return
`PlaceHolder.NoData`. The numeric `top_index` placeholder still returns `0`
when the player is unranked or its snapshot is not ready.

## In-Game Reference

```text
/BeastTokensAdmin placeholders [category] [page]
```

Permission:

```text
BeastTokens.Admin.Placeholders
```
