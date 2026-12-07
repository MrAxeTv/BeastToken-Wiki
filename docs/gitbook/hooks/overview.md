# Supported Hooks

BeastTokens has optional integrations. Install only the hooks you need.

Soft dependencies include:

```text
Multiverse-Core
PlaceholderAPI
TokenEnchant
Vault
LuckPerms
MythicMobs
Scyther
BlockTracker
PyroFishingPro
BeastLib
WildStacker
BeastWithdraw
```

## Hook Uses

| Hook | Use |
| --- | --- |
| PlaceholderAPI | Public placeholders and `External` currency reads through `Settings.PlaceHolderHook`. |
| Vault | Optional shop hook using `Prices.Vault`, economy actions, and an optional provider backed by an existing native currency. Configure `Options.Vault`; no `/Vault` command is added. |
| LuckPerms | Cached exact booster-permission lookup and event-driven player snapshot invalidation. |
| MythicMobs | MythicMobs drop rewards. |
| WildStacker | Stack-size drop multipliers. |
| PyroFishingPro | Fishing drop integration. |
| Scyther | Farming hook. |
| BlockTracker | Mining/block protection compatibility. |
| BeastWithdraw | Player withdraw command and note support. |
| TokenEnchant | TokenEnchant currency provider support. |
| AxMinionsExtension (optional addon) | Configurable minion upgrade workshop with BeastTokens currency prices and existing AxMinions money/action requirements. |

AxMinions support is distributed as a separate BeastTokens extension. Install
its jar in `plugins/BeastTokens/Extensions/`; it is not a required dependency
or bundled hook in the main plugin. See [AxMinions Upgrade
Extension](axminions-extension.md) for supported versions, configuration,
payments, and installation.

Use `/bta extensions` to inspect separate extension load results. Names are
green for `LOADED` and red for `FAILED`, with a short failure reason. A loaded
extension can still be waiting for its third-party hook; confirm readiness in
its console messages. See [Loaded Extensions](../commands/admin-commands.md#loaded-extensions).

MVdWPlaceholderAPI is not used. BeastTokens uses PlaceholderAPI for public
placeholders and configured `External` currency balance reads.
