# Drop Boosters

Global permission-based drop boosters are configured in:

```text
plugins/BeastTokens/boosters.yml
```

The same booster definitions apply to every enabled currency drop runtime.
Chance and quantity boosters are selected independently, and percentage and
multiplier boosters can both affect the same reward. Player-kill drops retain
their existing transfer behavior: they use chance boosters, but do not apply
quantity boosters to the amount removed from the defeated player.

## Resolved Player Snapshots

On the first booster lookup, BeastTokens resolves all configured chance and
quantity buckets for Mining, Farming, Fishing, Mobs, MythicMobs, and Player
drops into one small player snapshot. Every currency and drop listener reuses
those final values. The complete effective-permission collection is discarded
after the snapshot is built instead of being copied once per drop type.

The fallback lifetime is configured in `boosters.yml`:

```yml
Performance:
  PermissionCacheTicks: 20
```

The default `20` ticks is normally one second. Values are clamped to `1..1200`.
Changing this setting requires `/bta reload`.

When LuckPerms is installed, BeastTokens reads its context-aware cached exact
permission map instead of constructing Bukkit's `PermissionAttachmentInfo` set.
LuckPerms user-data and context events invalidate only the affected player's
snapshot. Other permission providers use the configured bounded fallback.
`/bta updateBoosters <player|*>` invalidates snapshots immediately for manual or
external permission workflows. Recalculation remains lazy until the next drop.

Booster selection intentionally requires `isPermissionSet` for the exact generated
permission node and verifies that exact effective entry is positively granted. It
does not use `hasPermission`. OP status or a broad `*` permission alone does not
select every booster, and an exact node set to `false` does not activate it. Assign
the exact booster node to the intended player or group.

## Entry Format And Priority

Each booster has an amount and priority. Like shop discounts, a smaller priority
number wins when the player has multiple matching permissions in the same
booster bucket.

```yml
QuantityBoosters:
  Percentage:
    Mobs:
      Diamond:
        Amount: 500
        Priority: 1
      Iron:
        Amount: 250
        Priority: 2
```

If the player has both permissions, `Diamond` wins because priority `1` is
smaller than priority `2`. Equal priorities keep the order in `boosters.yml`.

Priority is evaluated separately for each combination of:

- chance or quantity;
- percentage or multiplier;
- drop type such as Mobs, Mining, Farming, Fishing, or MythicMobs.

This means one selected percentage booster and one selected multiplier booster
can apply together.

## Version 1.1 Upgrade

When BeastTokens starts with a version `1.1` booster configuration, direct
numeric entries are converted automatically:

```yml
QuantityBoosters:
  Percentage:
    Mobs:
      Diamond: 500
```

becomes:

```yml
QuantityBoosters:
  Percentage:
    Mobs:
      Diamond:
        Amount: 500
        Priority: 1
```

Conversion preserves custom booster IDs and amounts. Within each booster bucket,
larger old amounts receive the smaller priority numbers so the booster that won
under the previous highest-amount behavior remains the preferred booster. If a
bucket already contains valid structured priorities, those priorities remain
unchanged and converted entries are ranked after them.

After conversion, `ConfigVersion` is `1.2`. The runtime schema is strict: every
booster entry must be a section containing both `Amount` and `Priority`; direct
numeric entries and incomplete sections are not valid version `1.2` entries.
The upgrade validates the complete result before replacing the original file and
keeps a backup. Invalid input or a failed save leaves the original untouched
instead of replacing custom boosters with bundled defaults.

## Permission Formats

Chance percentage:

```text
BeastTokens.<DropType>.ChancePercentageBooster.<BoosterId>
```

Chance multiplier:

```text
BeastTokens.<DropType>.ChanceMultiplierBooster.<BoosterId>
```

Quantity percentage:

```text
BeastTokens.<DropType>.PercentageBooster.<BoosterId>
```

Quantity multiplier:

```text
BeastTokens.<DropType>.MultiplierBooster.<BoosterId>
```

Examples:

```text
BeastTokens.Mobs.ChancePercentageBooster.Diamond
BeastTokens.Mining.ChanceMultiplierBooster.Fortune
BeastTokens.Farming.PercentageBooster.GoldenCarrot
BeastTokens.Fishing.MultiplierBooster.LuckOfTheSea
```

## Reloading Configuration

Permission changes are live, but edits to `boosters.yml` still require
`/bta reload`. The web editor schedules the same plugin reload after saving.

`/bta updateBoosters <player|*>` is normally unnecessary with LuckPerms, but it
remains available for other permission providers and API-driven workflows.
