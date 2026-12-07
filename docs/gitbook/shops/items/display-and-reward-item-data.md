# Display And Reward Item Data

BeastTokens separates display data from reward data.

Display data is what players see in the GUI. Reward data is what the player receives when `GiveItem` is true.

## Name And Lore Keys

| Key | Purpose |
| --- | --- |
| `DisplayName` | Name shown in the shop GUI. |
| `DisplayLores` | Lore shown in the shop GUI. |
| `Name` | Name applied to the given reward item. |
| `Lores` | Lore applied to the given reward item. |
| `DisplayLore` | Legacy display lore key. |
| `Lore` | Legacy reward lore key. |

## Example

```yml
custom_item_data:
  Material: BOOK
  Slot: 31
  DisplayName: "&aCustom Item Data"
  DisplayLores:
    - "&7DisplayLores is GUI-only."
    - "&7Lores and Name are applied to the given item."
  Name: "&aCustom Item Data"
  Lores:
    - "&7This line stays on the purchased item."
  Glow: true
  CustomModelData: 26
  GiveItem: true
  Buy:
    Price: 40
```

## Supported Item Data

Common item options:

```text
Material
Amount
Data
Slot
Slots
Page
DisplayName
DisplayLores
Name
Lores
Glow
Potion
CustomModelData
ItemModelData
CustomData
SkullTexture
Flags
Enchants
Sound
Update
Close
GiveItem
AmountLocked
```

## Potions on Older and Newer Servers

Configure a base potion by omitting `Level`:

```yml
Material: POTION
Potion:
  Type: STRONG_SWIFTNESS
  Color: "56:189:248"
```

`Potion.Type` accepts the base types available on the running server, including
`STRONG_` and `LONG_` variants where that potion supports them. BeastTokens
resolves supported old/new names such as `SPEED`/`SWIFTNESS`, `JUMP`/`LEAPING`,
and `INSTANT_HEAL`/`HEALING`. On 1.8, base potion data uses item durability and
preserves the existing splash bit, including splash strong or long potions.

To add a custom effect, supply a recognized effect `Type`, `Level`, and
`Duration`:

```yml
Material: POTION
Potion:
  Type: SPEED
  Level: 1
  Duration: 3600
  Color: "56:189:248"
```

`Level` is the zero-based amplifier (`1` gives level II). `Duration` is in
server ticks (`3600` is three minutes at 20 ticks per second). Custom effects
also work on the legacy potion API.

`Potion.Color` uses `red:green:blue`. When the server lacks the potion color API,
only that RGB tint is skipped; the base potion and custom effects remain and
use the vanilla color. Shared shop/menu item creation also skips `Flags` that
do not exist on the running server. `HIDE_POTION_EFFECTS` and
`HIDE_ADDITIONAL_TOOLTIP` resolve to the available equivalent flag. `Glow`
resolves an available enchantment.

The in-game editor captures potion bases, custom effects, and supported colors
without calling APIs absent on an older server. Custom model data is captured
only when its API exists. Editor icons also resolve material names available on
the running server.

Screenshot guidance: place `legacy-potion-shop-1-8.png` in this section after
capturing a 1.8.8 shop potion with its base/effect tooltip and the corresponding
in-game editor item. Show the vanilla potion color when the RGB API is absent.

## Custom Model Data

Use `CustomModelData` on Minecraft 1.14+:

```yml
CustomModelData: 26
```

Minecraft 1.21.2+ item model component can use:

```yml
ItemModelData: "your_namespace:your_model"
```

## Custom Data

Custom data can store plugin-specific tags on the reward item:

```yml
CustomData:
  - "category:ultimate"
  - "tradeable:true"
```

## Player Head Textures

`SkullTexture` supports either a Base64 texture value or a Minecraft player name:

```yml
Material: PLAYER_HEAD
SkullTexture: "%player%"
```

`%player%` uses the viewing player's name. BeastTokens checks the persistent BeastLib cache at `plugins/BeastLib/heads-data.yml` and applies its Base64 texture directly. This works on online-mode and offline-mode servers because the lookup does not depend on the server-assigned player UUID.

A literal player name up to 16 characters works as well:

```yml
Material: PLAYER_HEAD
SkullTexture: "MrAxeTv"
```

If a name is not cached yet, BeastLib requests it asynchronously from Mojang. Repeated GUI refreshes share the same throttled request; after the texture is cached, the next menu build or reopen displays it. Base64 values longer than 16 characters are still applied directly without a Mojang request.

This behavior applies to shop display items, purchased or sold trade items, buy/sell menu items, the selected transaction item, and shop-list menu items.

### Web Editor Preview

The web editor sends configured `SkullTexture` or `SkullName` Base64 Value data to its authenticated texture endpoint and renders that skin instead of the generic PLAYER_HEAD preview. Base64 custom heads are authoritative: if a custom texture cannot be downloaded, the editor leaves that preview unavailable for a later retry rather than caching the default player face under the custom value.

An unconfigured PLAYER_HEAD uses the editor's clean pixel-art default face. Standard and high-resolution Minecraft skin sheets are cropped from the face and hat-overlay regions, while an already-rendered square head icon is not cropped again.
