# Shop Items Overview

Shop items are configured under:

```text
Shops/<Shop>.yml -> Shop.Items.Pages.<page>.<item_id>
```

Example:

```yml
Shop:
  Items:
    Pages:
      "1":
        diamond:
          Material: DIAMOND
          Slot: 22
          Amount: 1
          DisplayName: "&bDiamond"
          DisplayLores:
            - "&7Buy: &f%buy_prices%"
          Buy:
            Price: 100
```

## Major Feature Groups

| Feature | Page |
| --- | --- |
| Display name, lore, material, custom model data | [Display And Reward Item Data](display-and-reward-item-data.md) |
| Buy, sell, multi-currency prices | [Buy, Sell, And Prices](buy-sell-prices.md) |
| Commands and click actions | [Item Actions](actions.md) |
| Player and server limits | [Stock Limits](stock-limits.md) |
| Permission gates | [Requirements And Permissions](requirements-and-permissions.md) |
| Lore placeholders | [Item Placeholders](placeholders.md) |

## Creating Items In The Web Editor

The Create Item panel has an item type selector before the item id and material fields.

| Type | Writes to | Notes |
| --- | --- | --- |
| Normal Shop Item | `Shop.Items.Pages.<page>.<item_id>` | Created in the first free non-reserved slot on the selected shop page. |
| Rotating Pool Item | `Shop.RotatingItems.Pages.<page>.Items.<item_id>` | Added to the selected page's rotating pool. Placement is controlled by that page's rotating target slots. |
| Empty Slot Filler | `Shop.EmptySlot.Items.<item_id>` | Used by the configured empty-slot filler pattern. Normal, rotating, and navigation items render above fillers. |

The `Add Pool Item` button in the Rotating Pool Items strip also creates a rotating pool item using the same item id and material fields.

## Visual Shop Studio

<figure><img src="../../assets/images/03-visual-shop-studio.png" alt="Visual Shop Studio with a selected item and rotating pool"></figure>

*The visual editor previews the live inventory layout, reserved navigation slots, rotating positions, fillers, item lore, and the selected item's structured settings.*
