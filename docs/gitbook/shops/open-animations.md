# Open Animations

Shop open animations are configured globally and can be overridden per shop.

Global path:

```text
shop-settings.yml -> Options.Animations.Open
```

Per-shop path:

```text
Shops/<Shop>.yml -> Shop.Animations.Open
```

## Animation Types

```text
SLIDE_LEFT_TO_RIGHT
SLIDE_RIGHT_TO_LEFT
SNAKE
DIAGONAL_WAVE
CENTER_OUT
SPIRAL
RANDOM_POP
RAIN
```

## Main Options

| Option | Description |
| --- | --- |
| `Enabled` | Enables the animation. |
| `Type` | Animation pattern. |
| `Triggers.FirstOpen` | Play the first time a player opens the shop view. |
| `Triggers.PageChange` | Play during next/previous/open page navigation. |
| `Triggers.ReturnFromTransaction` | Play when returning from buy/sell menus. |
| `Triggers.Reopen` | Play on other rebuilds. |
| `StartDelayTicks` | Delay before the first item appears. |
| `TickDelay` | Delay between animation steps. |
| `ItemsPerTick` | Number of slots revealed per step. |
| `AnimateEmptySlots` | Includes filler slots in the animation. |
| `LockClicksUntilFinished` | Prevents clicks until animation completes. |
| `PlaceholderItem` | Temporary item shown before the real item appears. |
| `Sounds` | Start, item, row, and finish sounds. |

## Bundled Advanced Examples

`Adventurers_Emporium.yml` uses a left-to-right guild-hall reveal, while
`Master_Merchant_Lab.yml` uses a spiral vault-opening reveal. Both animate
the first open and page changes, lock clicks until completion, and skip the
animation when returning from a transaction menu:

```yml
Animations:
  Open:
    Enabled: true
    Type: SLIDE_LEFT_TO_RIGHT # SPIRAL in Master_Merchant_Lab.yml
    Triggers:
      FirstOpen: true
      PageChange: true
      ReturnFromTransaction: false
      Reopen: false
    StartDelayTicks: 1
    TickDelay: 1
    ItemsPerTick: 4
    AnimateEmptySlots: true
    LockClicksUntilFinished: true
```

The full shop files also demonstrate a temporary stained-glass placeholder,
per-item pitch stepping, and distinct start/finish sounds.
