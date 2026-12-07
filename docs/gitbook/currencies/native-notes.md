# Native Notes

Native BeastTokens notes are item notes created by drops and admin commands.

Player withdraw commands are handled by BeastWithdraw when installed. BeastTokens native notes are still used for drops and `/bta giveNote`.

## Config Path

```text
Currencies/<CurrencyId>/setting.yml -> NoteItem
```

## Main Options

| Option | Description |
| --- | --- |
| `NBTKey` | Unique NBT key for this currency note. Keep this unique per currency. |
| `Item` | Bukkit material for the note item. |
| `CustomModelData` | Custom model data on 1.14+. |
| `Flags` | Bukkit item flags. |
| `Enchants` | Optional enchants. |
| `Hologram.Enabled` | Shows a name above dropped notes. |
| `Hologram.Name` | Hologram text. |
| `Glow` | Adds item glow. |
| `SkullName` | Player head texture or player name when using `PLAYER_HEAD`. |
| `Name` | Display name. |
| `Lore` | Lore lines. |
| `Sounds.Redeem` | Sound when redeemed. |
| `AmountOverrides` | Different visuals for different note value ranges. |

## Placeholders

Use these in note name, lore, and hologram:

```text
%note_amount%
%note_amount_raw%
%note_amount_short%
%note_stack%
%note_total_amount%
%note_total_amount_raw%
%note_total_amount_short%
%player%
%currency_id%
%currency_name%
%currency_prefix%
%symbol%
```

BeastWithdraw-style aliases also work:

```text
%amount%
%amount_raw%
%amount_short%
%stack%
%stacked-amount%
```
