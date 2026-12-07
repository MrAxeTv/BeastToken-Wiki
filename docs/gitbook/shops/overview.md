# Shops

Shops are GUI menus configured with YAML files.

Shop files live here:

```text
plugins/BeastTokens/Shops/
```

Global shop settings live here:

```text
plugins/BeastTokens/shop-settings.yml
```

## Main Features

- Buy items.
- Sell items.
- Command rewards.
- Random rewards.
- Multiple currencies.
- Alternative price selection.
- Per-player and server stock limits.
- Auto restock timers.
- Rotating shops.
- Shop list GUI.
- Shop signs.
- Open animations.
- Transaction confirm menus.

## Global Navigation Bar

The polished footer from the Beast Bazaar example is configured once under:

```text
plugins/BeastTokens/shop-settings.yml -> Options.NavigationBar
```

Its slots are relative positions `1..9` on the bottom row. They are still one-based: in a 54-slot shop, relative slot `1` becomes full GUI slot `46`, and relative slot `9` becomes full GUI slot `54`.

The bundled layout provides:

- a Bazaar Directory button on page 1 that uses `[OPEN_SHOP_MENU]`, then becomes Previous Page on later pages;
- a player profile with live page and economy context;
- a wallet that creates one live lore line for every currency actually used by the shop;
- a quick controls guide;
- a Next Page button that becomes Close on the final page.

`PreviousPage.FirstPage` and `NextPage.LastPage` are inherited replacements. They only need to define fields that differ from the main button:

```yml
NavigationBar:
  Items:
    PreviousPage:
      Slot: 1
      Commands:
        - "[PREVIOUS_PAGE]"
      FirstPage:
        Enabled: true
        Material: COMPASS
        Commands:
          - "[OPEN_SHOP_MENU]"
    NextPage:
      Slot: 9
      Commands:
        - "[NEXT_PAGE]"
      LastPage:
        Enabled: true
        Material: BARRIER
        Commands:
          - "[CLOSE_SHOP]"
```

Set a replacement's `Enabled` value to `false` to leave that footer slot empty when the page action is unavailable. Existing configs without `FirstPage` or `LastPage` retain their previous behavior.

The wallet uses `%shop_balances_lines%`. BeastTokens includes the shop default currency first, then deduplicates all enabled currencies found in item Buy/Sell price sets. The RGB line format is configurable at `Options.NavigationBar.ShopBalances.Line`.

## Beast Bazaar Preview

<figure><img src="../assets/images/01-main-shop-menu.png" alt="The in-game Beast Bazaar shop menu"></figure>

*The Beast Bazaar combines MiniMessage gradients, live rotating offers, balanced item rows, multi-currency wallet context, and page-aware global navigation.*

## Example Files

BeastTokens includes several example shops:

| File | Use |
| --- | --- |
| `Beast_Bazaar.yml` | Two-page Beast Bazaar with RGB styling, rotating offers, stock, potions, and polished navigation. |
| `Adventurers_Emporium.yml` | Two-page animated expedition market with refreshed classic trades, page-specific rotations, stock, custom/automatic price-lore variants, the three native wallets, actions, reward data, and an active `Prices.Vault` purchase. |
| `Master_Merchant_Lab.yml` | Ultimate two-page reference with a SPIRAL reveal, exact-pair plus 3/3, 2/3, and 1/3 native prices, rotations, shared/player stock, actions, permissions, custom rewards, manual lore, and an active Vault + Shards checkout. |
| `Crystal_Forge.yml` | Blue-gold miner's exchange for ores, gems, and forge supplies. |
| `Harvest_Haven.yml` | Green-gold farmer's market for crops and travel food. |
| `Arcane_Archive.yml` | Violet-cyan enchanting sanctuary for experience, catalysts, tomes, and relics. |
| `Tidal_Treasures.yml` | Aqua-blue oceanic exchange for monument materials, sea supplies, and recovered relics. |

Missing bundled examples are installed once without overwriting existing shop files. BeastTokens records this under:

```text
plugins/BeastTokens/.state/shop-examples-v1
```

While the `Shops` folder still contains at least one shop YAML file, this marker prevents an individual bundled example that you intentionally deleted from returning on every restart.

Deleting the entire `plugins/BeastTokens/Shops` folder—or leaving it with no `.yml` shop files—is treated as a full shop reset. On the next server restart or `/BeastTokensAdmin reload`, BeastTokens recreates the folder and restores all seven bundled shops, even when the marker already exists.

Existing populated `Shops` folders are not changed automatically. To install or refresh one bundled shop explicitly, use `/BeastTokensAdmin ShopManager defaults save <shop> [--overwrite]` with `Beast_Bazaar`, `Adventurers_Emporium`, `Master_Merchant_Lab`, `Crystal_Forge`, `Harvest_Haven`, `Arcane_Archive`, or `Tidal_Treasures`.

Older installations that have `Shops/.beasttokens-examples-v1` migrate that marker automatically and remove it from the `Shops` directory.
