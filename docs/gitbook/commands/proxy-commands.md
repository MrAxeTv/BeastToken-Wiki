# Proxy Commands

BeastTokens includes BungeeCord and Velocity proxy modules for network-level synchronization and admin balance actions.

Common proxy admin command names:

```text
/BeastTokensProxy
/BTP
/BeastTokenProxy
```

Common balance commands:

```text
/BTP add <player> <amount> [currency_id] [-s]
/BTP remove <player> <amount> [currency_id] [-s]
/BTP set <player> <amount> [currency_id] [-s]
```

Proxy admin permissions:

```text
BeastTokens.Admin
BeastTokens.admin
BeastTokens.Proxy.Admin
```

Use proxy commands when the target player may be on another backend server and you want the request routed to the correct Spigot server.
