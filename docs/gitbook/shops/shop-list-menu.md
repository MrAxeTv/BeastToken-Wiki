# Shop List Menu

The shop list menu is configured here:

```text
plugins/BeastTokens/Menus/shop-menu.yml
```

It can open from:

```text
/<currency> shops
/<currency> list
```

It can also register a direct command:

```yml
Menu:
  Command:
    Enabled: true
    Name: BeastTokensShops
    Aliases:
      - BTShops
      - ShopsMenu
    Permission: BeastTokens.Shop
```

## Default Layout

Fresh installs use a 54-slot marketplace with a calm sky-to-mint MiniMessage title, a mirrored pearl/sky/mint pane pattern, live player and wallet information, two balanced rows of shop cards, and a five-button footer:

```yml
Menu:
  Title: "<gradient:#7DD3FC:#6EE7B7><bold>BEAST MARKETPLACE</bold></gradient> <dark_gray>|</dark_gray> <gray>%page%/%maxpage%</gray>"
  Size: 54
  ShopSlots: [11, 12, 13, 14, 15, 16, 17, 20, 21, 22, 23, 24, 25, 26, 29, 30, 31, 32, 33, 34, 35, 38, 39, 40, 41, 42, 43, 44]
  Items:
    PlayerProfile:
      Slot: 3
    MarketGuide:
      Slot: 5
    Wallet:
      Slot: 7
    PreviousPage:
      Slot: 47
    PageStatus:
      Slot: 49
    Close:
      Slot: 50
    QuickGuide:
      Slot: 51
    NextPage:
      Slot: 53
  Shops:
    BeastBazaar:        { Shop: Beast_Bazaar,          Slot: 20 }
    AdvancedEmporium:   { Shop: Adventurers_Emporium,  Slot: 22 }
    MasterMerchantLab:  { Shop: Master_Merchant_Lab,   Slot: 24 }
    TidalTreasures:    { Shop: Tidal_Treasures,  Slot: 26 }
    CrystalForge:      { Shop: Crystal_Forge,    Slot: 30 }
    HarvestHaven:      { Shop: Harvest_Haven,    Slot: 32 }
    ArcaneArchive:     { Shop: Arcane_Archive,   Slot: 34 }
```

Slots are one-based. The seven bundled market cards use positions `20, 22, 24, 26, 30, 32, 34`. The marked right-side position `26` completes the upper row with Tidal Treasures, while the three newer land-based markets stay centered beneath it. Fixed information and navigation items never share those positions.

`EmptySlot.Items` may define explicit `Slots` lists. The bundled design uses that support to draw a white outer frame, light-blue inlays, and cyan accents symmetrically instead of repeating filler colors across every cell. An item without `Slots` remains the base filler for any unassigned position.

The header contains:

- a `%player%` head with the number of visible markets;
- a glowing marketplace guide;
- a live `%currency_name%` wallet using `%balance_formatted%`.

The footer adds page status and a trader handbook between previous, close, and next controls. Every name and lore line can use legacy colors, RGB tags, or MiniMessage gradients.

The bundled file is copied only when `plugins/BeastTokens/Menus/shop-menu.yml` is missing. Existing server menu files are preserved, so merge these title and slot values manually if you want the new presentation on an existing installation.

## Filters

```yml
Menu:
  Filters:
    ByCurrency: true
    RequirePermission: true
    HideMissingShops: true
```

| Option | Description |
| --- | --- |
| `ByCurrency` | Filters shops by the currency command context. |
| `RequirePermission` | Hides shops the player cannot use. |
| `HideMissingShops` | Hides buttons pointing to missing shop files. |

## Shop Placement

`AUTO` places shop buttons into `ShopSlots` if they do not define an explicit slot.

```yml
Menu:
  ShopPlacement:
    Mode: AUTO
```

`MANUAL` only shows buttons with explicit `Slot` or `Slots`.

## Beast Marketplace Example

<figure><img src="../assets/images/shop-list-menu.png" alt="Beast Marketplace directory with shop cards and navigation buttons"></figure>
