# Common Issues

## Placeholder Does Not Work

Check:

1. PlaceholderAPI is installed.
2. The placeholder starts with `%beasttokens_`.
3. The currency id is lowercase in the placeholder.
4. The currency exists and is enabled.

Example:

```text
%beasttokens_tokens_balance%
```

## Buy Price Is Blank Or Shows Free

If only lower-priced items lose their `%buy_prices%` text while more expensive
items still show a number, inspect `plugins/BeastTokens/discounts.yml`. A
targeted `FLAT` discount equal to or above `Buy.Price` reduces the primary
charge to zero. For example, a flat discount of `200` zeros prices `200` and
below, while prices `250` and `300` remain visible.

Current builds show the configured
`Lang/<language>.yml -> Shop.FreePriceFormat` value instead of a blank. Set it
to `"&aFree"` or, for numeric output, `"%symbol%0 %currency_name%"`.

Run `/BeastTokensAdmin administration validate` and inspect
`Logs/Validation/startup-latest.txt` for grouped flat-discount warnings. Also
verify which players have the explicit
`BeastTokens.ShopDiscount.<discount-id>` permission set. This behavior is
inside BeastTokens price resolution and is not caused by Paper, Leaf, or
PlaceholderAPI.

## Shop Does Not Open

Check:

1. The shop file exists under `plugins/BeastTokens/Shops/`.
2. The player has `BeastTokens.Shop`.
3. The player has the specific shop permission if configured.
4. The shop is visible for the currency command based on `Options.ShopList.FilterMode`.
5. The shop is not missing or disabled by validation.

Run:

```text
/BeastTokensAdmin administration validate
```

On older servers, raw emoji in configuration YAML and missing modern potion
methods could prevent files or items from loading. Current builds adapt to the
running YAML and item APIs. Unicode may appear as escaped text in saved YAML
while displaying normally in game. Potion RGB tint and unsupported item flags
are skipped when the server lacks those features; potion bases and custom
effects remain available. Renamed potion-tooltip flags resolve to the available
equivalent. See [Unicode configuration](../getting-started/configuration.md#unicode-on-older-servers)
and [Potion item data](../shops/items/display-and-reward-item-data.md#potions-on-older-and-newer-servers).

If the console reports `NoSuchMethodError` for
`me.mraxetv.beastlib.lib.tgui.gui.guis.Gui.open(org.bukkit.entity.Player)`,
BeastTokens and the loaded BeastLib GUI have incompatible binary signatures.
The original BeastLib 1.7.1–1.7.3 builds changed that method to accept
`HumanEntity`. Install BeastLib 1.7.5 or newer, containing the restored `Player`
compatibility overloads, and restart the server. The fixed build keeps both
signatures so existing BeastTokens JARs can continue to open their menus.

Malformed existing files, including currency `setting.yml`, are reported and
left unchanged before updates or migration. Correct the reported YAML syntax
before reloading.

If `/Gems shops` or `/Shards shops` opens an empty menu even though items use
that currency, check the currency-specific override:

```yml
Settings:
  ShopList:
    FilterMode: CURRENCY_USAGE
```

Current built-in Gems and Shards configurations add this default automatically
when no explicit `FilterMode` already exists. `DEFAULT_ONLY` intentionally
shows only shops whose primary `Shop.Currency` matches.

## Item Is Granted Before Buy Confirmation

Check whether the reward command is at the item root:

```yml
Buy:
  Price: 80000
Commands:
  - "[COMMAND] spawnermeta give GUARDIAN 1 %player%"
```

Root actions intentionally run on the initial click, so cancelling the buy
menu cannot undo that command. Move the list under `Buy` and use
`GiveItem: false` when the command itself delivers the reward:

```yml
GiveItem: false
Buy:
  Price: 80000
  Commands:
    - "[COMMAND] spawnermeta give GUARDIAN 1 %player%"
```

Run `/BeastTokensAdmin administration validate` and inspect
`Logs/Validation/startup-latest.txt`. Current builds warn about root
`Commands` or `RandomCommands` on tradable items. They also cancel and deny the
shop click directly, suppress an immediate duplicate callback, and open the
confirmation inventory on the next server tick for fork compatibility.

## Drop Does Not Reward

Check:

1. The currency drop type is enabled in `Currencies/<CurrencyId>/setting.yml`.
2. The drop file has a matching mob, block, crop, fish item, or MythicMobs id.
3. The world is not in `NoDropWorlds`.
4. The player has the needed drop permission if permissions are used.
5. Drop earning limits are not currently capping the player.

## MySQL Sync Is Delayed

BeastTokens 4.3.17's Hikari lifecycle log filter supports BeastLib's private
SLF4J namespace as well as the original interface. Install BeastLib 1.7.5
together with BeastTokens 4.3.17 and fully restart the server after replacing
the JARs. Private logging libraries reduce shared
class conflicts; they do not by themselves diagnose another plugin's network
disconnects.

If ProxySync is disabled or disconnected, MySQL stock and rotating shop updates can still recover through polling. Check:

```text
shop-settings.yml -> Options.StockLimits.Sync.RefreshSeconds
shop-settings.yml -> Options.RotatingShops.Sync.RefreshSeconds
```
