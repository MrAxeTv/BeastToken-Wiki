# Drop Types

All drop types require `Options.Drops.Enabled: true` in the main `config.yml`.
Set it to `false` to disable Player, Mobs, Mining, Farming, Fishing, and
MythicMobs drops for every currency, including related hooks, runtime tasks, and
block tracking. Apply the change with `/bta reload` or restart the server.
Re-enabling it respects each currency's individual drop settings. See
[Global Drops](overview.md#global-drops).

## Mob Drops

Path:

```text
Drops/mobs.yml
```

Example:

```yml
DropChances:
  Global:
    SKELETON:
      Chance: 100
      NumTokens: 1
  Worlds:
    world:
      CREEPER:
        Chance: 50
        NumTokens: 10
```

Mob options:

| Option | Description |
| --- | --- |
| `Chance` | Drop chance. `100` is guaranteed. |
| `NumTokens` | Amount rewarded. |
| `CustomName` | Optional entity custom name requirement. |
| `WildStackerMultiplier` | Optional WildStacker behavior. |

## Mining Drops

Path:

```text
Drops/mining.yml
```

Use block material names for mining rewards.

`Options.StripedWoodDrops` is configured independently in each currency's
`Drops/mining.yml`. When enabled, successfully stripping a configured log or
wood block with an axe can award that currency. When disabled or missing, that
currency does not reward stripped-wood interactions.

Mining rewards reject cancelled or denied protection events. Stripped-log
rewards receive an additional final-state check on the next server tick because
another plugin can deny the interaction after BeastTokens' `MONITOR` callback.
The final event must remain uncancelled, neither interaction result may be
`DENY`, and the world block must be the exact stripped form of the original log
or wood. If an island or region plugin restores the original block, no custom
reward, currency, message, sound, floor drop, or earning-limit progress is
produced.

The global tracking switch in `plugins/BeastTokens/config.yml` takes precedence over
every currency's tracking settings:

```yml
Options:
  Drops:
    Enabled: true
    BlockTracking:
      Enabled: false
```

The default is `true`, which keeps the existing per-currency behavior. When
`Options.Drops.BlockTracking.Enabled` is `false`,
`Options.BlockTracking.Enabled` and `Options.BlockTracking.TrackPiston`
in `Currencies/<CurrencyId>/Drops/mining.yml` are overridden and no tracker is
initialized. With global drops enabled, mining and farming reward rules still
run, including for placed and piston-moved blocks. Run `/bta reload` or restart
the server after changing either global switch.
Disabling tracking preserves stored markers; re-enabling it reapplies the
per-currency settings.

During upgrade, an explicitly configured old main `Options.BlockTracking.Enabled`
value is moved under `Options.Drops.BlockTracking.Enabled` unless an explicit
value already exists at the new path. Per-currency tracking paths are unchanged.

When enabled, placed-block tracking is evaluated once for the physical block,
even when several currencies configure the same material. The marker is consumed once on
the actual block break and the same result is applied to every tracking-enabled
currency; setting `Options.BlockTracking.Enabled: false` in a currency's
`Drops/mining.yml` keeps that currency's tracking disabled. Stripping a placed log does not consume its marker before
the later break.

On Minecraft 1.16.4 and newer, the built-in tracker shares one sparse cache
across all currencies. It writes changed positions immediately to the chunk PDC
under `beasttokens:block_tracking_positions`. After a loaded chunk's cache is
initialized, clean/current-format natural-block misses are memory-only and add
no per-position marker. Negative Y and tall-world positions are supported, and
cached chunk data is discarded on chunk/world unload.

Older built-in `blocks.<x>_<y>_<z>.Natural` markers are recognized and migrated
the first time that chunk is checked, so that initial access can write the
compact replacement and migration guard. The old tree is then left untouched
and ignored, avoiding a risky full chunk-PDC cleanup while preserving all
unrelated tags. The `EXPERIMENTAL` tracker and the pre-1.16.4 legacy backend keep
their existing storage behavior.

## Farming Drops

Path:

```text
Drops/farming.yml
```

Use crop or block material names for farming rewards.

When global drops are enabled, farming rewards remain controlled by the currency's farming settings when
the [global block-tracking switch](#mining-drops) is disabled.

## Fishing Drops

Path:

```text
Drops/fishing.yml
```

Use item material names for fishing rewards.

## MythicMobs Drops

Path:

```text
Drops/mythic-mobs.yml
```

Use MythicMobs mob ids for rewards.

## Player Drops

Path:

```text
Drops/player.yml
```

Use player kill events when enabled.

## WildStacker

Mob drops can multiply reward amount or chance by the WildStacker stack size.

```yml
WildStackerMultiplier:
  Enabled: true
  Type: CHANCE
```

Types:

```text
TOKENS
CHANCE
```
