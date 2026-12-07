# Item Actions

Actions are strings in `Commands` or `RandomCommands`.

Put navigation and information-button actions at the item root. Put purchase
rewards under `Buy.Commands` or `Buy.RandomCommands`, and sell effects under
`Sell`; root actions on a tradable item run on the initial click, including
the click that only opens a confirmation menu.

## Commands

`Commands` runs every listed action.

```yml
Buy:
  Price: 250
  Commands:
    - "[COMMAND] lp user %player% permission settemp example.reward true 1d"
    - "[MESSAGE] &aYour command reward was activated."
```

`RandomCommands` selects one entry.

```yml
Buy:
  Price: 90
  RandomCommands:
    - "[COMMAND] give %player% diamond 2"
    - "[COMMAND] give %player% emerald 4"
    - "[COMMAND] give %player% iron_ingot 16"
```

A random-only action list is valid; it does not need a dummy regular command.

## Purchase Reward Placement

Do not put a purchase reward at the item root. This runs the reward as soon as
the item is clicked, before affordability checks and before a transaction menu
is confirmed:

```yml
Buy:
  Price: 80000
Commands:
  - "[COMMAND] spawnermeta give GUARDIAN 1 %player%" # Wrong: immediate click action
```

Nest the reward under `Buy` and disable the additional physical GUI-item
reward for command-delivered items:

```yml
GiveItem: false
AmountLocked: true
Buy:
  Price: 80000
  Commands:
    - "[COMMAND] spawnermeta give GUARDIAN 1 %player%"
```

Validation reports a warning when a tradable item contains root `Commands` or
`RandomCommands`. Keeping the warning is acceptable only when those entries
are deliberately ordinary click actions rather than a buy/sell reward.

## Give Item

Command reward items usually set:

```yml
GiveItem: false
AmountLocked: true
```

If `Buy.Commands` or `Buy.RandomCommands` is present and `GiveItem` is not true, BeastTokens treats the item as a command reward.

## Supported Action Types

| Action | What it does |
| --- | --- |
| `[COMMAND] <command>` | Runs command from console. |
| `[OP_COMMAND] <command>` | Runs command as the player with temporary OP. |
| `[P_COMMAND] <command>` | Runs command as the player. |
| `[MESSAGE] <message>` | Sends a message to the viewer. |
| `[BROADCAST] <message>` | Broadcasts a message. |
| `[CHAT] <message>` | Sends chat as the player. |
| `[OPEN_SHOP] <shop>` | Opens another shop. |
| `[OPEN_SHOP_MENU]` | Returns to the configured shop browser while preserving the currency used to open the shop. |
| `[CLOSE_SHOP]` | Closes the shop. |
| `[REFRESH_SHOP]` | Refreshes the current shop. |
| `[NEXT_PAGE]` | Opens the next shop page. |
| `[PREVIOUS_PAGE]` | Opens the previous shop page. |
| `[OPEN_PAGE] <page>` | Opens a specific page. |
| `[CONNECT] <server>` | Sends player to a Bungee server. |
| `[SOUND] <sound>` | Plays a sound to the player. |
| `[BROADCAST_SOUND] <sound>` | Broadcasts a sound. |
| `[WITHDRAW_MONEY] <amount>` | Takes Vault money as a non-atomic action side effect. |
| `[DEPOSIT_MONEY] <amount>` | Gives Vault money as an action side effect. |
| `[WITHDRAW_TOKEN] <amount>` | Takes tokens. |
| `[DEPOSIT_TOKEN] <amount>` | Gives tokens. |
| `[WITHDRAW_EXP] <amount>L` | Takes EXP levels or points. |
| `[DEPOSIT_EXP] <amount>L` | Gives EXP levels or points. |
| `[ADD] <amount>` | Transaction menu amount button. |
| `[REMOVE] <amount>` | Transaction menu amount button. |
| `[CONFIRM_BUY]` | Transaction menu buy confirm. |
| `[CONFIRM_SELL]` | Transaction menu sell confirm. |
| `[CANCEL]` | Transaction menu cancel. |

## Delay And Chance Modifiers

Actions support modifiers such as delay and chance.

```yml
Buy:
  Commands:
    - "[MESSAGE] &aImmediate purchase message."
    - "[MESSAGE] &eThis message runs about two seconds later. <delay=40>"
    - "[COMMAND] give %player% diamond 1 <chance=25>"
```

Delay is measured in server ticks and chance is a percentage. Put modifiers at
the end of a command when possible.

For purchases that must fail when a player cannot afford Vault money, use a
[Vault shop price](../../hooks/vault-and-external-currencies.md) with `Prices.Vault`
instead of `[WITHDRAW_MONEY]`.
