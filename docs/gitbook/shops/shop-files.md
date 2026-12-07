# Shop Files

Every shop file has a `Shop` section and usually an `Items` section.

```yml
Shop:
  Currency: Tokens
  Size: 54
  Title: "&8Example Shop"
  Aliases:
    - exampleshop

  Items:
    Pages:
      "1":
        diamond:
          Material: DIAMOND
          Slot: 22
          Amount: 1
          DisplayName: "&bDiamond"
          Buy:
            Price: 100
```

## Shop Options

| Option | Description |
| --- | --- |
| `Currency` | Default currency for this shop. |
| `Size` | Inventory size, multiple of 9 from 9 to 54. |
| `Title` | GUI title. Supports placeholders and formatting used by the plugin. |
| `Aliases` | Direct commands that open this shop. |
| `TransactionMenu.Enabled` | Overrides global transaction menu setting for this shop. |
| `PriceLore.Enabled` | Overrides automatic main-shop price lore for every item in this shop. |
| `PriceLore.Layout` | Selects `SINGLE_LINE` or `MULTILINE`; an item-level layout takes priority. |
| `Sounds.Click` | Sound when clicking. |
| `Sounds.ShopOpen` | Sound when opening. |
| `Animations.Open` | Optional per-shop opening reveal, triggers, placeholder, click lock, and sounds. |
| `PriceSelection` | Default multi-price behavior; shop side, item, item side, and Buy/Sell sections can override it. |
| `RotatingItems` | Optional rotating item pools. |
| `Items.Pages` | Normal shop items. |
| `EmptySlot` | Filler items for empty slots. |

Price-lore precedence is item, shop, then
`shop-settings.yml -> Options.PriceLore.MainShop`. Price-selection precedence
is `Shop.PriceSelection`, shop Buy/Sell, item `PriceSelection`, item
Buy/Sell, then `Buy.PriceSelection` or `Sell.PriceSelection`.

`EmptySlot.Items.<id>.Slots` does not place fillers. Choose their coverage
with `EmptySlot.Pattern.Type`; use a normal page item with `Slot` or `Slots`
when a decoration must occupy exact positions.

## Slot Numbering

Shop YAML uses one-based slot numbers. Slot `1` is the top-left cell, slot `9` is the top-right cell, and each following row continues from left to right.

```text
Row 1:  1  2  3  4  5  6  7  8  9
Row 2: 10 11 12 13 14 15 16 17 18
Row 3: 19 20 21 22 23 24 25 26 27
Row 4: 28 29 30 31 32 33 34 35 36
Row 5: 37 38 39 40 41 42 43 44 45
Row 6: 46 47 48 49 50 51 52 53 54
```

The valid range is `1..Shop.Size`. A 54-slot shop therefore accepts slots `1..54`; BeastTokens converts them internally to inventory API indexes `0..53`. Do not configure slot `0`. The number `64` is a possible item stack amount, not a GUI slot.

## Creating A Shop In The Web Editor

Open the **Shops** section and click **+ Create New Shop** on the row below the shop selector and **Reload** button. Enter a shop id and, optionally, an economy id.

The shop id can contain letters, numbers, underscores, and hyphens. BeastTokens rejects duplicate shop ids and unknown economies before writing anything.

The new `plugins/BeastTokens/Shops/<shop>.yml` file starts with:

- the selected economy, or the default economy when left blank;
- a 54-slot inventory;
- page `1`;
- one centered example item that can be replaced in the visual editor.

After creation, the new shop is loaded and selected automatically.

## Empty Slot Patterns

Empty slot fillers can fill unused inventory slots.

```yml
EmptySlot:
  Enabled: true
  Pattern:
    Type: BORDER
  Items:
    black_filler:
      Material: BLACK_STAINED_GLASS_PANE
      DisplayName: " "
```

Pattern examples:

```text
ALL
TOP
BOTTOM
TOP_BOTTOM
LEFT
RIGHT
SIDES
BORDER
RECTANGLE
CHECKERBOARD
```
