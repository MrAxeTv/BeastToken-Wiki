# Drops

BeastTokens can reward currencies from gameplay events.

Drop files live under each currency:

```text
plugins/BeastTokens/Currencies/<CurrencyId>/Drops/
```

Default drop files:

```text
mobs.yml
mining.yml
farming.yml
fishing.yml
mythic-mobs.yml
player.yml
drop-setting.yml
```

Each currency can enable or disable each drop type:

```yml
Settings:
  TokenDrops:
    Mobs:
      Enabled: true
    Mining:
      Enabled: true
```

The main `config.yml -> Options.Drops.Enabled` controls drops for all currencies
and defaults to `true`. When enabled, each currency's `setting.yml` determines
which drop types run. Fresh Tokens enable Mining only. Gems, Shards, and
administrator-created currencies start with every drop type disabled.
During upgrade, an obsolete `Options.TokenDrops`
section is removed from `config.yml` after the normal pre-migration backup is
created; its values do not override the existing currency files.

The old server-level `plugins/BeastTokens/Drops/` folder is no longer read or
migrated. If an older installation still has that folder, copy any settings you
want to keep into `Currencies/Tokens/Drops/` and then remove the old folder.
The internal `core/src/main/resources/Drops/` directory is different: it remains
the jar template used to seed a missing per-currency Drops folder.

## Global Drops

Set this in the main `config.yml` to disable Player, Mobs, Mining, Farming,
Fishing, and MythicMobs drops for every currency:

```yml
Options:
  Drops:
    Enabled: false
    BlockTracking:
      Enabled: true
```

Apply changes with `/bta reload` or a server restart. While global drops are
disabled, drop listeners, related hooks, runtime tasks, and block tracking are
inactive. Existing block markers and tracked earning-limit totals are retained.
Set `Options.Drops.Enabled` back to `true` to resume the drop types enabled in
each currency's `setting.yml`.

## Global Block Tracking

The main `config.yml -> Options.Drops.BlockTracking.Enabled` defaults to `true`,
which preserves each currency's tracking settings. Set it to `false` to
override all per-currency block and piston tracking and prevent trackers from
initializing. Apply changes with `/bta reload` or a server restart.

While `Options.Drops.Enabled` is `true`, this tracking switch does not disable
mining or farming rewards. Configured rewards
can still apply to player-placed and piston-moved blocks while tracking is
off, and existing stored markers are not cleared. See the
[global configuration example](../getting-started/configuration.md#global-block-tracking)
and [Mining Drops](drop-types.md#mining-drops) for the per-currency paths.

Upgrading moves the old main `Options.BlockTracking.Enabled` value to
`Options.Drops.BlockTracking.Enabled` when the new value has not been explicitly
configured. An explicit value at the new path takes precedence. The
per-currency paths in `Drops/mining.yml` are unchanged.

## Runtime Model

When global drops are enabled, BeastTokens creates one drop runtime for every enabled currency whose balance
provider can receive rewards. A shared listener set then evaluates each gameplay
event against those runtimes. It does not register a duplicate mining, farming,
fishing, mob, MythicMobs, or player listener for every currency.

At load time, the listener builds immutable indexes for configured block,
farming, fishing, and mob keys. A gameplay event therefore visits only currencies
that actually configure that material or entity, and the identical base drop
permission is checked once per event. MythicMobs ids and PyroFishing tier/level/
world data use matching caches instead of rescanning configuration on every drop.

On Minecraft 1.16.4 and newer, enabled native placed-block protection shares
one sparse loaded-chunk cache across currencies. After the loaded chunk state is
initialized, clean/current-format natural mining misses stay in memory, while
marker additions, removals, and one-time legacy migration write through to
compact chunk PDC data so restart protection is retained.

This means one valid event can independently reward multiple configured
currencies, while each currency still uses its own drop YAML, chances, worlds,
messages, sounds, floor-drop behavior, and earning limits. Read-only currencies
are skipped safely.

Permission-based chance and quantity boosters are configured globally in
`plugins/BeastTokens/boosters.yml`. One bounded player snapshot supplies booster
values to every currency and drop type; LuckPerms changes invalidate it through
the hook. See [Drop Boosters](boosters.md) for cache settings, priority rules,
permission formats, and automatic version `1.1` configuration conversion.

Per-event messages, timed messages, and floor-drop holograms resolve bare
balance/spent aliases against the currency awarding that drop. They fetch only
the currency/player values present in the template, so a plain reward message
does not read every enabled wallet or spent-total provider. Floor holograms call
PlaceholderAPI only when an unresolved percent placeholder remains.

## Reward Options

Common options include:

| Option | Description |
| --- | --- |
| `Message.Enabled` | Sends a drop reward message. |
| `Message.Type` | `CHAT`, `ACTIONBAR`, `TITLE`, or `SUBTITLE`. |
| `TimedMessage` | Batches earned amounts over a delay. |
| `FloorDrop.Enabled` | Drops a native note item on the ground instead of direct balance. |
| `Sound.Enabled` | Plays a sound after a successful reward. |
| `NoDropWorlds` | Disables global drops in specific worlds. |
