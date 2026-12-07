# Placeholders

Public `%beasttokens_...%` placeholders are registered through PlaceholderAPI
with the identifier:

```text
beasttokens
```

Currency ids are used in lowercase:

```text
%beasttokens_tokens_balance%
%beasttokens_gems_balance_raw%
```

For currency ids containing `-` or `_`, the normalized form without those characters also works.

Compact aliases must be unique. If both `Gold-Points` and `Gold_Points` exist,
`goldpoints` is ambiguous and returns the invalid-placeholder message. Use
the exact `gold-points` or `gold_points` id. Exact ids take precedence over
compact aliases.

## Request Responses

Configure public PlaceholderAPI response messages under `PlaceHolder` in the
active `Lang/<language>.yml`:

| Language path | Default | Used when |
| --- | --- | --- |
| `PlaceHolder.Invalid` | `&cInvalid BeastTokens placeholder: %placeholder%` | Unknown names, unknown or disabled currencies, malformed/non-positive positions, invalid drop selectors, or invalid shop ids. |
| `PlaceHolder.PlayerRequired` | `&cPlayer required` | A valid player-dependent request has no player context. |
| `PlaceHolder.Loading` | `!⚠ Loading ⚠!` | A valid wallet is actively loading, or the first balance-top snapshot has an active or queued rebuild. |
| `PlaceHolder.Unavailable` | `&cData unavailable` | A valid wallet is unloaded without an active load, or the first balance-top snapshot is absent and no rebuild is active or queued. |
| `PlaceHolder.NoData` | `&7No data` | A published balance-top position, spent-top row, or offline player name has no result. |

`%placeholder%` in the invalid message is replaced with the full requested
PlaceholderAPI string, including the surrounding percent signs. It adds no
public placeholder family. For example:

| Request | Result with the default language |
| --- | --- |
| `%beasttokens_tokens_balnce%` | `Invalid BeastTokens placeholder: %beasttokens_tokens_balnce%` in red. |
| `%beasttokens_balance%` | `Invalid BeastTokens placeholder: %beasttokens_balance%` in red; public balances require a currency id. |
| `%beasttokens_tokens_balance%` | The player's formatted Tokens balance, or `Player required`, `!⚠ Loading ⚠!`, or `Data unavailable` according to context and wallet state. |

These response rules apply to the public `%beasttokens_...%` expansion. The
numeric `top_index` contract remains `0` when unranked or not ready; without a
player context it returns `PlaceHolder.PlayerRequired`.

## Language Messages Without PlaceholderAPI

BeastTokens replaces its own balance placeholders before the optional
PlaceholderAPI pass. In applicable currency-aware language, command, and menu
messages where BeastTokens supplies a player or explicit amount, these
therefore work even when PlaceholderAPI is not installed:

| Placeholder | Returns |
| --- | --- |
| `%balance%` | Current message currency using the configured/grouped number format. |
| `%balance_raw%` | Ungrouped raw balance. |
| `%balance_formatted%` | Abbreviated short balance, such as `1.5k` with the bundled suffixes. |
| `%balance_short%` | Alias of `%balance_formatted%`. |
| `%balance_formated%` | Legacy misspelled alias of `%balance_formatted%`. |

Currency-qualified forms can select a wallet explicitly inside a BeastTokens
message:

```text
%beasttokens_gems_balance%
%beasttokens_gems_balance_raw%
%beasttokens_gems_balance_formatted%
```

These replacements are context-sensitive: BeastTokens must know the player or
the explicit balance being formatted. Other plugins still need PlaceholderAPI.
The specialized `Shop.BalancePriceFormat` supports `%balance%` and
`%balance_raw%`; see [Currency Messages](currencies/messages.md) for language
examples and context details.

## Currency Metadata

| Placeholder | Returns |
| --- | --- |
| `%beasttokens_<currency_id>_id%` | Currency id. |
| `%beasttokens_<currency_id>_currency_id%` | Currency id. |
| `%beasttokens_<currency_id>_prefix%` | Currency prefix. |
| `%beasttokens_<currency_id>_currency_prefix%` | Currency prefix. |
| `%beasttokens_<currency_id>_display_name%` | Display name. |
| `%beasttokens_<currency_id>_name%` | Display name. |
| `%beasttokens_<currency_id>_symbol%` | Currency symbol. |

## Balance

| Placeholder | Returns |
| --- | --- |
| `%beasttokens_<currency_id>_balance%` | Current player's formatted balance. |
| `%beasttokens_<currency_id>_balance_raw%` | Current player's raw balance. |
| `%beasttokens_<currency_id>_balance_formatted%` | Current player's short balance. |
| `%beasttokens_<currency_id>_balance_formated%` | Legacy misspelled alias of `balance_formatted`. |
| `%beasttokens_<currency_id>_balance_short%` | Same as formatted. |
| `%beasttokens_<currency_id>_balance_raw_<player_name>%` | Offline or cached player's raw balance. |

## Top Lists

Balance-top placeholders read the last completed immutable snapshot for the
requested currency. Resolving several rows in a GUI therefore performs
constant-time in-memory position/rank lookups rather than repeating file reads,
SQL queries, or a full sort for every placeholder. Names and formats are
unchanged.

Snapshots rebuild on the `Options.BalanceTop.Update` schedule. All File, SQL,
and TokenEnchant source reads plus sorting run on the dedicated balance-top
worker; where applicable, the loaded-online overlay is captured across ticks
with a cooperative two-millisecond primary-thread target checked between player
records. A single third-party provider call must finish and may exceed that
target. TokenEnchant follows its provider's authoritative `getBalanceTop` cache
on the worker and skips per-online-player primary-thread reads.
Results can be up to one refresh interval behind live balances. Before the
first snapshot is published, `top_player` and `top_balance` position
placeholders return `PlaceHolder.Loading` only while a rebuild is active or
queued; otherwise they return `PlaceHolder.Unavailable`. A missing row in a
published snapshot returns `PlaceHolder.NoData`. Missing spent-top rows also
return `PlaceHolder.NoData`. `top_index` returns `0` when the player is unranked
or the snapshot is not ready, and `PlaceHolder.PlayerRequired` when no player
context is supplied. A refresh
failure leaves the previous snapshot available. See
[Plugin Configuration](getting-started/configuration.md#balance-top-cache)
for refresh triggers and storage-provider coverage.

| Placeholder | Returns |
| --- | --- |
| `%beasttokens_<currency_id>_top_index%` | Current player's one-based balance rank, or `0` when unranked/not ready. |
| `%beasttokens_<currency_id>_top_player_<position>%` | Player at balance top position. |
| `%beasttokens_<currency_id>_top_balance_<position>%` | Formatted balance at position. |
| `%beasttokens_<currency_id>_top_balance_raw_<position>%` | Raw balance at position. |
| `%beasttokens_<currency_id>_top_balance_formatted_<position>%` | Short-formatted balance at position. |
| `%beasttokens_<currency_id>_top_balance_formated_<position>%` | Legacy misspelled alias of `top_balance_formatted`. |
| `%beasttokens_<currency_id>_top_balance_short_<position>%` | Alias of `top_balance_formatted`. |
| `%beasttokens_<currency_id>_top_spent_player_<position>%` | Player at spent top position. |
| `%beasttokens_<currency_id>_top_spent_balance_<position>%` | Formatted spent amount at position. |
| `%beasttokens_<currency_id>_top_spent_balance_raw_<position>%` | Raw spent amount at position. |

The balance-top amount variants work for every enabled currency and mirror the
regular balance formats. The unsuffixed variant uses the configured grouped
number format, `_raw_` removes grouping, and `_formatted_` uses the abbreviated
short format. For example, the first Gems entry can be displayed with:

```text
%beasttokens_gems_top_balance_1%
%beasttokens_gems_top_balance_raw_1%
%beasttokens_gems_top_balance_formatted_1%
```

## Rotating Shop Timers

| Placeholder | Returns |
| --- | --- |
| `%beasttokens_rotating_timer_<shop_id>%` | Formatted time until the shop rotates. |
| `%rotating_timer%` | Local shop item timer placeholder. |
| `%beasttokens_rotating_seconds_timer_<shop_id>%` | Seconds until rotation. |

## Drop Earning Limits

Default currency:

```text
%beasttokens_drop_earning_limit_time_left%
%beasttokens_drop_earning_limit_time_left_mining%
%beasttokens_drop_earning_limit_time_left_seconds_fishing%
%beasttokens_drop_earning_limit_max_raw_mobs%
%beasttokens_drop_earning_limit_earned_mythicmobs%
```

Explicit currency:

```text
%beasttokens_tokens_drop_earning_limit_time_left%
%beasttokens_gems_drop_earning_limit_max_fishing%
%beasttokens_shards_drop_earning_limit_earned_raw_mining%
```

Supported drop type suffixes:

```text
mobs
mining
farming
fishing
mythicmobs
```

## In-Game Reference

Admins can view placeholder examples in-game:

```text
/BeastTokensAdmin placeholders [category] [page]
/BeastTokensAdmin placeholder [category] [page]
```

Permission:

```text
BeastTokens.Admin.Placeholders
```
