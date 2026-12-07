# Item Placeholders

Shop item lore can use BeastTokens local placeholders. These are replaced by BeastTokens when building the menu.

## Price Placeholders

| Placeholder | Description |
| --- | --- |
| `%buy_prices%` | Buy prices; follows the current GUI's multiline setting. A fully discounted positive price uses `Shop.FreePriceFormat`. |
| `%buy_prices_lines%` | Buy prices forced to one lore line per currency. A fully discounted positive price uses `Shop.FreePriceFormat`. |
| `%sell_prices%` | Sell prices; follows the current GUI's multiline setting. |
| `%sell_prices_lines%` | Sell prices forced to one lore line per currency. |
| `%required_prices%` | Required prices for the selected price mode. |
| `%required_prices_lines%` | Required prices as multiple lines. |
| `%missing_prices%` | Missing required balances. |
| `%missing_prices_lines%` | Missing prices as multiple lines. |
| `%balance_prices%` | Player balances for involved currencies. |
| `%balance_prices_lines%` | Player balances as multiple lines. |
| `%buy_balance_prices%` | Player balances for currencies used by the buy action. |
| `%buy_balance_prices_lines%` | Buy-action balances forced to multiple lines. |
| `%sell_balance_prices%` | Player balances for currencies used by the sell action. |
| `%sell_balance_prices_lines%` | Sell-action balances forced to multiple lines. |
| `%affordable%` | Whether the player can afford the item. |

The shared `%prices%` and `%required_prices%` aliases, including their
`*_lines` variants, use the same Free display in a buy context. Numeric scalar
placeholders such as `%buy_price%` and `%price%` still return `0`, and
`%price_original%` retains the pre-discount amount. The Free entry is only for
display; it is not added to payment or audit maps.

Normal price placeholders follow `Options.PriceLore.MainShop` in the main
shop and `Options.PriceLore.BuySellMenu` in confirmation menus. Forced
`*_lines` placeholders ignore those switches.

When using these placeholders to handcraft the normal shop lore, disable the
automatic block for that item:

```yml
PriceLore:
  Enabled: false
DisplayLores:
  - "&7Required:"
  - "&b%buy_prices_lines%"
  - "&7Missing:"
  - "&c%missing_prices_lines%"
```

## Stock Placeholders

| Placeholder | Description |
| --- | --- |
| `%buy_stocklimit%` | Max buy stock. |
| `%buy_stocklimit_bought%` | Amount already bought. |
| `%buy_stocklimit_avilible%` | Available buy stock. Legacy spelling is used by existing configs. |
| `%buy_stocklimit_lore%` | Auto-generated buy stock lore. |
| `%sell_stocklimit%` | Max sell stock. |
| `%sell_stocklimit_sold%` | Amount already sold. |
| `%sell_stocklimit_lore%` | Auto-generated sell stock lore. |

## Item And Menu Placeholders

| Placeholder | Description |
| --- | --- |
| `%player%` | Viewing player name. In `SkullTexture`, resolves the cached Mojang texture by name and therefore also works on offline-mode servers. |
| `%page%` | Current page. |
| `%maxpage%` | Max page. |
| `%amount%` | Selected transaction amount. |
| `%item_name%` | Selected item name. |
| `%item_material%` | Selected item material. |
| `%item_lore%` | Selected item lore. |
| `%rotating_timer%` | Local rotating shop timer. |

## Shop Navigation Placeholders

These placeholders are designed for the global footer under `shop-settings.yml -> Options.NavigationBar`. They also work in normal shop items while that shop is open.

| Placeholder | Description |
| --- | --- |
| `%shop_balances%` | Player balances for the shop default currency and every currency used by Buy/Sell prices in the current shop, joined on one line. |
| `%shop_balances_lines%` | The same balances forced to one lore line per currency. Use this in `DisplayLores`. |
| `%shop_currency_count%` | Number of unique currencies represented by the current shop. |

Each generated balance entry uses:

```text
Options.NavigationBar.ShopBalances.Line
```

That line receives the matching currency context, so `%currency_name%`, `%symbol%`, `%balance%`, and `%balance_formatted%` refer to that specific wallet instead of always referring to Tokens.

## PlaceholderAPI Inside Lore

You can also use PlaceholderAPI placeholders if PlaceholderAPI is installed:

```yml
DisplayLores:
  - "&7Your Tokens: &f%beasttokens_tokens_balance%"
```
