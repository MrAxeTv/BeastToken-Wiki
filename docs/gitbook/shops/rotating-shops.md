# Rotating Shops

Rotating shops select items from a pool and place them into configured slots.

## Config Path

```text
Shops/<Shop>.yml -> Shop.RotatingItems
```

## Basic Cycle Timer

`CYCLE` rotates after a number of seconds.

```yml
Shop:
  RotatingItems:
    Enabled: true
    TimerSettings:
      Type: CYCLE
      Time: 900
```

## Timestamp Timer

`TIMESTAMP` rotates at fixed times.

```yml
Shop:
  RotatingItems:
    Enabled: true
    TimerSettings:
      Type: TIMESTAMP
      TimeZone: "Europe/Zagreb"
      Time:
        - "08:00"
        - "20:00"
```

Supported timestamp examples:

```text
20:00
11:00 PM
Mon 20:00
Monday 08:30 PM
28 Jan 20:00
28 Jan 2027 20:00
2027-11-10 23:33
```

## Storage

Global storage:

```text
shop-settings.yml -> Options.RotatingShops.Storage.Type
```

Per-shop override:

```yml
Shop:
  RotatingItems:
    Storage:
      Type: Default
```

Supported values:

```text
File
Mysql
SQLite
Default
```

Use MySQL when multiple Spigot servers should share the same selected rotating items.

## Rotation Commands

These commands run when the rotation changes:

```yml
Shop:
  RotatingItems:
    Commands:
      - "say The Ultimate Market rotation has changed."
```

## Rotation Countdown

The Comet Pickaxe shows the time until its offer refreshes using `%rotating_timer%`.

<figure><img src="../assets/images/rotating-shop.png" alt="Comet Pickaxe tooltip with the countdown to the next offer refresh"></figure>
