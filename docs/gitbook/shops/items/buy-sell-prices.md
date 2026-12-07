# Buy, Sell, And Prices

Shop items can buy, sell, or both.

## Buy Only

```yml
buy_only_item:
  Material: TOTEM_OF_UNDYING
  Slot: 31
  AmountLocked: true
  Buy:
    Price: 750
```

## Sell Only

```yml
sell_only_item:
  Material: COBBLESTONE
  Amount: 32
  Slot: 30
  Sell:
    Price: 3
```

## Buy And Sell

```yml
diamond:
  Material: DIAMOND
  Amount: 8
  Slot: 20
  Buy:
    Price: 80
  Sell:
    Price: 18
```

## Multiple Currency Prices

Use `Prices` to require or offer multiple currencies. Fresh installations
include the native `Tokens`, `Gems`, and `Shards` examples. The optional
`Vault` shop hook uses the server's economy without creating another currency.

```yml
multi_currency_bundle:
  Material: GOLD_INGOT
  Amount: 16
  Slot: 22
  Buy:
    Prices:
      Tokens: 60
      Gems: 5
```

Charge the server's Vault economy through the normal price engine:

```yml
vault_purchase:
  Material: GOLDEN_CARROT
  Amount: 8
  Slot: 23
  Buy:
    Prices:
      Vault: 2500
```

Enable `config.yml -> Options.Vault.Enabled` to use the hook. It adds no
currency folder or `/Vault` command and displays this price as `$2,500`. If
the hook is disabled or Vault has no usable provider, the payment is blocked
without charging another currency. In mixed prices, each line keeps its own
format. Existing `Prices.Money` entries still use an existing Money currency;
they are not automatically changed to the Vault hook.

## Discounts That Reach Zero

Discounts are configured in `plugins/BeastTokens/discounts.yml`. A player is
eligible for an entry through `BeastTokens.ShopDiscount.<discount-id>`. Discount
selection continues to use the explicit `isPermissionSet` check; this feature
does not change it to `hasPermission` or grant discounts merely because a
player is an operator.

A `FLAT` discount applies to the primary `Buy.Price`. If the discount is equal
to or larger than that price, the charge resolves to zero. Percentage discounts
such as `Amount: 100` can also resolve the complete buy price to zero.

BeastTokens renders a fully discounted positive price with this language value
instead of leaving `%buy_prices%` blank:

```yml
Shop:
  FreePriceFormat: "&aFree"
```

`Shop.FreePriceFormat` supports the normal currency placeholders plus
`%amount%`, `%amount_raw%`, `%price%`, and `%price_raw%`. To show a numeric zero
instead, use:

```yml
Shop:
  FreePriceFormat: "%symbol%0 %currency_name%"
```

The display-only value is used by buy price lists, forced multiline variants,
required-price aliases, transaction menu lore, and `%removed_prices%` in the
checkout message. Scalar placeholders such as `%buy_price%`, `%price%`, and
`%removed_amount%` remain numeric `0`. `%price_original%` still shows the
positive price before discount, while `%removed_prices_raw%` stays empty
because no currency was charged.

This does not add a zero entry to payment, event, audit, or total-spent maps.
Sell prices and genuine items configured without a positive buy price are also
unchanged.

Flat discounts do not remove positive `Buy.Prices.<currency>` entries. If one
of those remains, it is still charged and the payable price is shown normally.

With `Options.Administration.StartupValidation.Enabled: true`, startup and
reload validation aggregate warnings when a targeted `FLAT` discount can zero
configured `Buy.Price` values. The same check runs with:

```text
/BeastTokensAdmin administration validate
```

Warnings are also written to
`plugins/BeastTokens/Logs/Validation/startup-latest.txt`. They identify items
that can become completely free separately from items that retain additional
`Buy.Prices` charges.

## Automatic Price Lore

With the bundled `Options.PriceLore.Enabled: true`, the main shop GUI appends a localized buy and sell block automatically. `Options.PriceLore.MainShop.Layout` chooses the default language templates:

- `SINGLE_LINE` uses `Shop.Item.Lore.BuyPrice` and `Shop.Item.Lore.SellPrice`.
- `MULTILINE` uses `Shop.Item.Lore.BuyPriceMultiline` and `Shop.Item.Lore.SellPriceMultiline`.

Each multiline language key is a YAML list. The bundled templates use `%buy_prices_lines%` and `%sell_prices_lines%`, so every configured currency receives its own lore line.

<figure><img src="../../assets/images/multiline-price-lore.png" alt="Trinity Market Beacon tooltip showing Tokens, Gems, and Shards on separate price lines"></figure>

Override the global choice for one shop:

```yml
Shop:
  PriceLore:
    Enabled: true
    Layout: MULTILINE
```

Override that shop choice for one item:

```yml
PriceLore:
  Enabled: true
  Layout: SINGLE_LINE
```

Resolution is item, then shop, then the global setting. `ShowPriceLore: true/false` remains supported as a legacy per-item enabled override, but new configurations should use `PriceLore.Enabled`.

When automatic lore is enabled, do not also add `%buy_price_lore%`,
`%sell_price_lore%`, `%buy_prices%`, or `%sell_prices%` to
`DisplayLores`, or the selected block will appear twice.

Disable automatic lore on an item when intentionally building a custom block:

```yml
custom_price_item:
  Material: GOLD_INGOT
  Slot: 22
  PriceLore:
    Enabled: false
  DisplayLores:
    - "&7Compact: &f%buy_prices%"
    - "&7Forced lines:"
    - "&b%buy_prices_lines%"
  Buy:
    Prices:
      Tokens: 100
      Gems: 5
      Shards: 12
```

The normal placeholders obey `Options.PriceLore.MainShop.MultilinePrices`.
The `*_lines` variants always split one currency per generated lore line.
Use a bare placeholder or a legacy color such as `&b` directly before a
forced multiline placeholder; this lets continuation lines preserve their color.

Price and balance placeholder formatting is configured independently for each GUI. The normal shop reads `Options.PriceLore.MainShop`, while the confirmation inventories read `Options.PriceLore.BuySellMenu`. Both sections explicitly define `MultilinePrices`, `MultilineBalances`, and `RepeatPrefixOnMultiline`; there are no shared fallback formatting keys directly under `Options.PriceLore`. `Layout` only selects the automatic main-shop language template.

## Price Selection Modes

`ALL` charges every configured currency. Listing all three first-run wallets
creates a 3-of-3 requirement:

```yml
Buy:
  Prices:
    Tokens: 300
    Gems: 12
    Shards: 45
  PriceSelection:
    Mode: ALL
    RequiredCurrencies: 0
```

`FIRST_AFFORDABLE` checks prices in YAML order. It succeeds only when at
least `RequiredCurrencies` entries are affordable, then charges the first
affordable entries until that count is reached.

Require any two of the three wallets:

```yml
Buy:
  Prices:
    Tokens: 450
    Gems: 18
    Shards: 70
  PriceSelection:
    Mode: FIRST_AFFORDABLE
    RequiredCurrencies: 2
```

Allow any one of the three wallets:

```yml
Buy:
  Prices:
    Tokens: 500
    Gems: 25
    Shards: 100
  PriceSelection:
    Mode: FIRST_AFFORDABLE
    RequiredCurrencies: 1
```

For an exact two-currency recipe, list only those two currencies and use
`Mode: ALL`. The bundled `Master_Merchant_Lab.yml` places exact 2-currency,
3-of-3, any-2-of-3, and any-1-of-3 examples beside one another on page 1.

## Currency Overrides

The shop has a default currency:

```yml
Shop:
  Currency: Tokens
```

An item can override it:

```yml
Currency: Gems
```

Buy and sell can also override it independently:

```yml
Buy:
  Currency: Tokens
  Price: 55
Sell:
  Currency: Shards
  Price: 8
```

## Amount Locked

When `AmountLocked` is true, players cannot change the transaction amount in the confirm menu.

```yml
AmountLocked: true
```

When false, prices and stock scale with the selected amount.
