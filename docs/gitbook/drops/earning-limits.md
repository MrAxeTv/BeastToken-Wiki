# Drop Earning Limits

Drop earning limits cap how much a player can earn from drops during a time period.

Config path:

```text
Currencies/<CurrencyId>/Drops/drop-setting.yml -> Settings.DropEarningLimits
```

## Enable

```yml
Settings:
  DropEarningLimits:
    Enabled: true
```

## Storage

```yml
Storage: Auto
```

Supported values:

| Storage | Behavior |
| --- | --- |
| `Auto` | Uses database storage when the currency uses database storage and it is available, otherwise file. |
| `File` | Stores tracking under player YAML files. |
| `MySQL` | Stores tracking in a per-currency MySQL table. |
| `SQLite` | Stores tracking in SQLite. |

## Modes

`GLOBAL` uses one shared cap across supported drop types.

```yml
Mode: GLOBAL
Limits:
  Global: 100
```

`PER_TYPE` gives each drop type its own cap.

```yml
Mode: PER_TYPE
Limits:
  Global: 100
  Mobs: 200
  Mining: 150
  Farming: 150
  Fishing: 150
  MythicMobs: 200
```

## Reset Timer

Interval reset:

```yml
ResetTimer:
  Type: INTERVAL
  Every:
    Days: 1
```

Scheduled reset:

```yml
ResetTimer:
  Type: SCHEDULED
  At: "00:00"
```

Supported scheduled examples:

```text
00:00
Monday 12:00
1 00:00
1 Jan 00:00
1 Jan 2027 00:00
2027-11-10 23:33
```

## Permission Profiles

Players with a profile permission can use a different cap.

```yml
PermissionProfiles:
  Vip:
    Enabled: true
    Permission: BeastTokens.Drops.EarningLimits.Vip
    Priority: 10
    Mode: PER_TYPE
    Limits:
      Global: 500
      Mobs: 1000
```

## Admin Tracking Edits

These commands edit tracked earned amounts, not configured max limits.

```text
/BeastTokensAdmin DropEarningLimits reset <player> [all/global/mobs/mining/farming/fishing/mythicmobs] [profile]
/BeastTokensAdmin DropEarningLimits set <player> <amount> [all/global/mobs/mining/farming/fishing/mythicmobs] [profile]
```

Permission:

```text
BeastTokens.Admin.DropEarningLimits
```
