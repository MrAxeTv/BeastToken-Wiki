# AxMinions Upgrade Extension

AxMinionsExtension is an optional BeastTokens addon that opens a configurable
upgrade workshop from the Upgrade button in AxMinions' existing minion menu.
It supports BeastTokens currency costs alongside AxMinions' existing money
and action requirements, including price previews on the native Upgrade button.
The AxMinions jar and its other management actions
remain unchanged.

## Requirements And Installation

Use **BeastTokens 4.3.17**, which includes the checked trading API and
extension lifecycle support, **BeastLib 1.7.5**, and **AxMinions**. This addon is
for ordinary Paper/Spigot server threading; Folia is unsupported. Follow
AxMinions' Minecraft and Java requirements for the server version you run.

1. Build the project or obtain the matching `AxMinionsExtension-<version>.jar`.
2. Place the addon jar in `plugins/BeastTokens/Extensions/`. This is a
   BeastTokens extension, so do not place its jar directly in `plugins/`.
3. Restart the server. The addon detects AxMinions automatically and creates
   `plugins/BeastTokens/Extensions/AxMinionsExtension/config.yml`.
4. Add prices in `plugins/AxMinions/minions/<type>.yml` and apply them with
   `/axminions reload`.
5. Open a minion's usual AxMinions menu and click Upgrade.

Use `/bta reload` after changing the addon's configuration. Restart after
adding, removing, or replacing extension or plugin jars; changing a jar and
running a configuration reload does not replace its loaded classes.

The addon attempts to connect whenever AxMinions is enabled, regardless of its
version number. It checks required API methods, GUI slots, and the native click handler.
The old `Hook.SupportedVersions` setting is ignored and can be removed.
Automated API checks use the released AxMinions `1.0.21` jar as a verification
baseline; this is not a version restriction or a guarantee that future API
changes will work. Test the complete GUI on your server after plugin updates.

## Upgrade Prices

Keep each level's existing range, speed, items, and other AxMinions settings.
Add currency requirements to its `requirements` section:

```yml
upgrades:
  '2':
    range: 1
    speed: 180
    requirements:
      actions: 250
      money: 2000
      BeastTokens-tokens: 100
      BeastTokens-gems: 5
  '3':
    range: 2
    speed: 160
    requirements:
      actions: 1000
      money: 0
      BeastTokens-tokens: 250
      BeastTokens-gems: 10
```

Level 2 requires **100 Tokens plus 5 Gems plus 2,000 money**, and the minion
must have completed 250 actions. Actions are a milestone and are not deducted.
`money` still uses the economy selected by AxMinions, such as Vault or
PlayerPoints. Set it to `0` explicitly when no money payment is wanted.

The grouped equivalent is also supported:

```yml
requirements:
  actions: 250
  money: 0
  beasttokens:
    tokens: 100
    gems: 5
```

Currency IDs and the `BeastTokens-` prefix are matched without case
sensitivity. IDs refer to configured BeastTokens currency IDs. All positive
prices are charged together. A zero custom price removes that currency cost;
negative, non-finite, malformed, empty-ID, and duplicate currency entries are
invalid. Do not list the same ID in both flat and grouped form.

Only enabled, writable native **File, MySQL, and SQLite** currencies are
supported through the BeastTokens checked payment API. The player's currency
data must already be loaded. `External`, Vault, and TokenEnchant currency
aliases are not accepted as `BeastTokens-<id>` wallets. Native `money` remains
available through AxMinions' selected economy. Missing providers and unknown
positive-price currency IDs block checkout.

Costs must fit the currency's supported precision. Whole-number wallets
reject fractional prices. The addon also rejects a price when the provider's
numeric API cannot represent it exactly. If `money` resolves to the same
native BeastTokens wallet already listed as a custom cost, checkout is
blocked; combine that charge into one entry instead.

### Requirement Inheritance

Custom prices use the **last explicitly declared `requirements` section** at
or below the selected level. A later level with no `requirements` section
inherits that whole custom-price section. A later level declaring a new
`requirements` section replaces the previous custom-price set, even when the
new section contains only `actions` or `money`.

`money` and `actions` retain AxMinions' individual-key inheritance: omitting
either key keeps its most recently configured value. Use explicit `money: 0`
or `actions: 0` to clear it. For predictable configuration, specify all desired
requirements at every priced level. Upgrade level keys must be positive and
listed in ascending order; only the next consecutive level can be purchased.

## Native Upgrade Button

Hover the gold Upgrade button in AxMinions' main minion menu to inspect the
current-to-next level, every token and money price, the player's balances,
and completed/required actions. The addon keeps this tooltip visible when
AxMinions redraws the button. Clicking it opens the 54-slot workshop; purchases
still require the workshop's confirmation step.

Native price and balance previews use `GUI.RefreshTicks`, shared with the
workshop. The default is 20 ticks and the minimum is 5 ticks. The native tooltip
always previews the next upgrade; the workshop also lets players inspect
other levels on its roadmap.

Customise the native tooltip under `GUI.NativeButton`:

```yml
GUI:
  NativeButton:
    Name: '&b&lUPGRADE WORKSHOP'
    Lore:
      - '&7Level: &f%current_level% &8> &f%next_level%'
      - '&bUpgrade costs:'
      - '%cost_lines%'
      - '&7Actions: &f%actions%&7/&f%required_actions%'
      - '%status%'
      - '&eClick to open the workshop.'
    CostLine: '&7- &f%currency%: &e%price% &8(&7Balance: &f%balance%&8)'
    Free: '&aNo currency cost'
    Invalid: '&cUpgrade prices unavailable'
```

`%cost_lines%` expands into a separate `CostLine` for each required currency,
including AxMinions' native money. If customised lore omits the marker, the
price rows are appended automatically. A price remains visible if its wallet
or balance is unavailable. Invalid requirements show the invalid state rather
than a free price; a maximum-level minion shows the maximum-level state.

`Name` and `Lore` accept `%type%`, `%current_level%`, `%next_level%`, `%actions%`,
`%required_actions%`, and `%status%`. `CostLine` additionally accepts
`%currency_id%`, `%currency%`, `%price%`, `%balance%`, `%shortfall%`, and
`%payment_status%`. These are local template tokens, not public PlaceholderAPI
placeholders. Prices, balances, and shortfalls use BeastTokens'
`Utils.formatNumber` and the default currency's `Settings.BalanceFormat` in
`plugins/BeastTokens/Currencies/<default-currency>/setting.yml`. For example,
`###,##0.##` displays `2000.512` as `2,000.51` and `20000.5565` as `20,000.56`.
The workshop uses the same formatter. Display rounding does not change the
actual charge or quote; a positive amount that would display as zero falls
back to its exact decimal text.

Install the matching updated main BeastTokens JAR together with the addon so
the shared formatter is available, then restart the server.

Keep existing configuration files. Missing new settings use defaults, and the
old shipped invitation lore is replaced in memory. Custom names and lore stay
as configured, with automatic price rows when needed. Use `/bta reload` after
editing the config; restart after replacing the addon JAR.

## The Upgrade Workshop

The default workshop is a 54-slot inventory with:

- The real minion item and head texture, current level, and selected level.
- Current and selected range, action interval, storage, and multiplier.
- An action progress bar with completed, required, and remaining actions.
- A price card for every currency, showing its price, balance, and shortfall.
- Separate pagination for prices and the level roadmap.
- Past and future level previews, with purchase available only for the next level.
- A separate confirmation screen and a return button to the native minion menu.

The preview refreshes automatically. Checkout reads the current requirements,
balances, owner, distance, and minion level again; a changed quote must be
reviewed again. Each confirmation purchases exactly one level. The addon
prevents repeated GUI callbacks and concurrent upgrades from charging the
same minion twice.

Customise the workshop in the addon's `config.yml`:

| Config path | Purpose |
| --- | --- |
| `GUI.Title` | Inventory title. |
| `GUI.NativeButton.Name` / `Lore` | Native Upgrade button text with level, action, status, and multiline price previews. |
| `GUI.NativeButton.CostLine` | One native tooltip row per currency, including price and balance tokens. |
| `GUI.NativeButton.Free` / `Invalid` | Native tooltip text when no payment is required or the prices are invalid. |
| `GUI.RefreshTicks` | Native tooltip and workshop price/balance refresh interval; default 20 ticks, minimum 5. |
| `GUI.Progress.*` | Progress bar width and completed/remaining segments. |
| `GUI.CurrencyMaterials.<id>` | Currency card material, such as `gems: DIAMOND`. |
| `GUI.Slots.*` | Positions of cards, navigation, and buttons. |
| `GUI.Items.<item>.Material` | Button or card material where applicable. |
| `GUI.Items.<item>.Name` | Display name. |
| `GUI.Items.<item>.Lore` | Lore lines. |
| `GUI.Labels.*` | Status text used inside the menu. |
| `Messages.*` | Player-facing result and error messages. |

Configured slots are **one-based `1..54`**. Slot `1` is the top-left cell.
Keep ordinary elements separate; Confirm and Cancel deliberately reuse roadmap
positions on the confirmation screen. Invalid layouts fall back to the safe
default layout and report the problem in the console.

Menu tokens such as `%type%`, `%current_level%`, `%selected_level%`,
`%progress%`, `%currency%`, `%price%`, `%balance%`, `%shortfall%`, and `%level%`
are local to these templates. The default configuration lists the available
tokens and their contexts. They do not register public PlaceholderAPI
placeholders.

## Access And Compatibility

```yml
Hook:
  Enabled: true
Security:
  RequireOwner: true
  Permission: BeastTokens.AxMinions.Upgrade
  MaximumDistance: 16
Debug:
  AccessChecks: false
```

The permission defaults to true. Revoke it through your permission manager to
deny access. Setting `Security.Permission` to an empty string disables that
additional permission check. With `RequireOwner: true`, only the minion owner
may upgrade it; permission alone does not bypass ownership. The default
maximum distance is 16 blocks, and the player must remain in the same world.
AxMinions' `axminions.*` permission can allow its native management GUI to open,
but does not bypass the addon's `Security.RequireOwner` check. The addon compares
the player's UUID with the minion's stored owner UUID, rather than comparing ranks
or player names. A valid, available minion is also required.

### Diagnosing An Access Denial

Access failures use separate language paths in
`plugins/BeastTokens/Extensions/AxMinionsExtension/config.yml`:

| Path | Meaning |
| --- | --- |
| `Messages.Permission` | The configured upgrade permission is denied. |
| `Messages.NotOwner` | Ownership is required and the recorded owner UUID differs. |
| `Messages.WrongWorld` | The player and minion are in different worlds. |
| `Messages.TooFar` | The player is beyond the configured maximum distance. |

An invalid minion or unavailable integration is reported as unavailable instead
of blaming permissions. Missing new settings receive defaults in memory without
rewriting the existing file. Custom translations and intentionally blank message
strings remain intact.

If one player can upgrade and another with the same rank cannot, collect the
exact denial message before changing permissions or ownership settings:

1. Set `Debug.AccessChecks: true` in the addon's configuration and run
   `/bta reload`.
2. Ask the affected player to reproduce the denied attempt once.
3. Read the matching console record. It includes the access reason, player UUID,
   minion owner UUID, configured permission and effective permission result,
   player/minion worlds, distance and configured maximum distance.
4. Check those actual values against the minion's recorded ownership, the
   permission manager's effective result and the player's location. The same
   rank does not guarantee those values match another player's.
5. Set `Debug.AccessChecks: false` again and run `/bta reload`.

Diagnostics do not grant access or change the ownership, world or distance
policy. Do not disable ownership merely to hide a denial. If the workshop opens
but a payment fails, use [Payments And Recovery](#payments-and-recovery) below;
that is a separate check.

This correction changes only the addon. If BeastTokens 4.3.17 and BeastLib 1.7.5
are already installed, replace only the corrected
`AxMinionsExtension-4.3.17.jar` in `plugins/BeastTokens/Extensions/` and fully
restart. Do not keep two addon JARs installed.

### Hook Compatibility

Disabling the hook, missing or disabling BeastLib, running Folia,
or failing API/GUI compatibility checks blocks AxMinions management menus
while the addon is present. This prevents stock upgrade handling from ignoring
custom prices. A configuration that puts AxMinions' tool-removal and upgrade
buttons in the same slot is also rejected.

The console reports the detected AxMinions version and the failed check or API
binding error. Player message `Messages.Incompatible` reports that the integration
is unavailable and asks an administrator to check the console. On load, the old
default message blaming the AxMinions version is replaced in memory; custom
wording is preserved and the existing config file is not rewritten.

Use `/bta extensions` to check whether the addon loaded. Its name appears in
green with `LOADED`, or in red with `FAILED` and a short reason. The aliases are
`/bta extension` and `/bta extensions list`; the permission is
`BeastTokens.Admin.Extensions`. See [Loaded Extensions](../commands/admin-commands.md#loaded-extensions).
This command requires the updated main BeastTokens JAR and a restart.

`LOADED` confirms extension startup, not readiness of the AxMinions hook. Also
check the startup console for `[AxMinionsExtension] Hooked into AxMinions`
and `upgrade menus ready.` The list reports recorded loader attempts and does
not rescan the extension folder or load new JARs.

If clicking Upgrade does not open the workshop, check for an addon menu error
and its full exception stack. The older `Could not open AxMinions upgrade menu: null`
warning came from clearing a read-only GUI item map; the corrected addon uses
the GUI library's `clearItems()` method. Replace the addon JAR and restart to
load this fix.

When uninstalling the addon, remove its custom-price configuration or replace
those prices with stock requirements first. AxMinions itself does not read
`BeastTokens-*` prices after the addon is removed.

## Payments And Recovery

The addon uses online wallet APIs and the currencies' existing persistence
behavior. It does not introduce another balance database or perform direct
per-player SQL reads for upgrades. Successful payments confirm immediate
wallet changes; they are not a distributed transaction across plugins or
servers.

Money verification accepts the exact decimal result or the exact result of the
provider's double addition/subtraction. For example, a double-based provider can
return `0.1000000000003638` after subtracting `5000` from `5000.1`. This ordinary
precision difference does not block the upgrade. An unchanged balance is rejected;
other unexpected changes still require review.

All prices are checked before any debit. If a later payment is rejected, the
addon attempts to refund only earlier confirmed debits. An unknown payment
outcome is never blindly retried or refunded. Failed compensation or an
uncertain level change creates an incident in:

```text
plugins/BeastTokens/Extensions/AxMinionsExtension/recovery.yml
```

The incident blocks further addon upgrades for that minion across reloads and
restarts. Console records include an operation ID and payment details for
reconciliation. An administrator must inspect the player's balances and
minion level, correct any discrepancy, then remove the resolved incident from
`recovery.yml` and run `/bta reload`. Do not clear incidents merely to retry a
payment. An unreadable recovery journal blocks upgrades until it is repaired.

For an uncertain payment, new incident `Reason` values retain the currency,
provider class, required amount, before/after balances and failure reason. Older
incidents may contain only `Payment outcome unknown for money`. Ask the server
administrator for the matching `[AxMinionsExtension] Uncertain upgrade debit:`
console line, using the incident's `Operation` ID. That line distinguishes an
unexpected balance delta from a provider error. This message occurs before the
addon attempts a level change; it does not indicate missing upgrade permission.
Removing a minion's equipped tool does not clear its saved recovery incident.

## Screenshot Placement

Add real in-game screenshots after live verification:

1. **Workshop overview:** below “The Upgrade Workshop,” show the minion icon,
   current/next statistics, action progress, two currency costs, and roadmap.
2. **Price pagination:** below the workshop feature list, show a second price
   page on a level with more configured prices than the visible card count.
3. **Future-level preview:** beside the roadmap explanation, show a future
   level selected with preview-only status.
4. **Confirmation:** after the checkout explanation, show the full prices and
   Confirm/Cancel buttons before purchase.
5. **Native price preview:** below "Native Upgrade Button," hover the gold
   Upgrade item in the usual AxMinions menu. Show current/next level, Tokens
   and Gems plus a money price, wallet balances, and action progress. Capture
   the tooltip after an AxMinions menu refresh so its retained prices are visible.

Use the configured slot layout and real server state; do not present a
mockup as a verified in-game screen.
