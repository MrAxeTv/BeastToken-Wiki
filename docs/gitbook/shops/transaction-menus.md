# Transaction Menus

Transaction menus let players confirm buy and sell actions and change the amount.

Global setting:

```text
shop-settings.yml -> Options.TransactionMenu.Enabled
```

Per-shop override:

```yml
Shop:
  TransactionMenu:
    Enabled: true
```

Menu files:

```text
plugins/BeastTokens/Menus/buy-menu.yml
plugins/BeastTokens/Menus/sell-menu.yml
```

## Premium Default Layout

Fresh installations receive matching 45-slot Buy Order and Sell Order
terminals. Both menus use the Beast Bazaar black, purple, and blue glass
backdrop, MiniMessage gradients, mirrored amount controls, and live price and
balance displays. The purchase terminal uses an emerald confirmation button;
the sales terminal uses a gold confirmation button.

All positions are one-based:

| Slots | Purpose |
| --- | --- |
| `3`, `5`, `7` | Player order profile, terminal guide, and relevant currency balances. |
| `14` | Live purchase cost or sale payout quote. |
| `20`, `21`, `22` | Add `16`, `8`, or `1` to the selected quantity. |
| `23` | Preview the selected shop item. |
| `24`, `25`, `26` | Remove `1`, `8`, or `16` from the selected quantity. |
| `31` | Confirm the purchase or sale. |
| `32`, `33`, `41` | Live quantity meter, cancel button, and controls guide. |

The wallet, quote, selected item, confirmation, and quantity meter use
`Update: true`, so their `%amount%`, price, balance, and stock values refresh
after an amount change. Static profile and amount-control items are not rebuilt
by the menu's once-per-second refresh task.

{% hint style="info" %}
Bundled menu changes do not overwrite existing
`plugins/BeastTokens/Menus/buy-menu.yml` or `sell-menu.yml` files. Back up and
replace those files manually if you want to adopt the new defaults on an
existing server.
{% endhint %}

The selected shop click is cancelled before any action runs, repeated copies
of the same physical click are ignored, and the confirmation inventory opens
on the next server tick. This keeps the inventory transition safe on Spigot,
Paper, Leaf, and compatible forks. Purchase rewards still belong under
`Buy.Commands`; a root `Commands` list is an immediate item-click action and
does not wait for confirmation.

## Payment Failures

If a payment provider rejects a buy or sell payment, checkout stops before
rewards or sale-item removal. Earlier successful payments in a multi-currency
checkout are reversed when possible. The selected `Lang/<language>.yml` file
controls the resulting messages:

| Language path | When it is used |
| --- | --- |
| `Shop.PaymentFailed` | Payment could not complete and any earlier payments were restored. |
| `Shop.PaymentRollbackFailed` | At least one earlier payment could not be restored; staff must check the server log and reconcile the affected balance. |

Existing native currencies can override these paths under
`Messages.Shop.PaymentFailed` and `Messages.Shop.PaymentRollbackFailed` in
their `setting.yml`. The Vault shop hook has no currency file and uses the
language messages. Provider failures and failed reversals are also logged.

## Button Actions

| Action | Description |
| --- | --- |
| `[ADD] 1` | Adds to selected amount. |
| `[REMOVE] 1` | Removes from selected amount. |
| `[CONFIRM_BUY]` | Confirms purchase. |
| `[CONFIRM_SELL]` | Confirms sale. |
| `[CANCEL]` | Returns to the previous menu. |
| `[SELECTED_ITEM]` | Special item type for the selected shop item preview. |

## Placeholders

Common transaction menu placeholders:

```text
%player%
%item_name%
%item_material%
%item_lore%
%amount%
%buy_prices%
%buy_prices_lines%
%sell_prices%
%sell_prices_lines%
%balance_prices%
%balance_prices_lines%
%buy_stocklimit_lore%
%sell_stocklimit_lore%
```

When a positive buy price is completely removed by a discount, buy price
placeholders and the completed purchase's `%removed_prices%` use
`Lang/<language>.yml -> Shop.FreePriceFormat`. Amount buttons recalculate this
on every quantity change. `%removed_amount%` remains `0`, and
`%removed_prices_raw%` remains empty because the purchase did not remove a
currency balance.

## Player Head Preview In The Web Editor

Menu items with `Material: PLAYER_HEAD` and a Base64 `SkullTexture` or `SkullName` render that exact custom texture in the web editor.

For `SkullTexture: "%player%"`, the web editor shows a crisp default Steve face because there is no viewing Minecraft player in the browser. This is only a preview placeholder. The live buy, sell, or shop-list GUI still resolves the head for the player who opened it, including on offline-mode servers.

## In-Game Examples

<figure><img src="../assets/images/06-buy-sell-transaction-menus.png" alt="Beast Buy Order and Beast Sell Order side by side, showing their quantity and confirmation controls"></figure>

<figure><img src="../assets/images/multi-currency-checkout.png" alt="Trinity Market Beacon checkout quoting 150 Tokens, 10 Gems, and 20 Shards"></figure>
