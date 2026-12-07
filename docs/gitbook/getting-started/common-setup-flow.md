# Common Setup Flow

Use this order when setting up a server from scratch.

## 1. Choose Storage

Single server:

```yml
Options:
  Storage:
    Type: File
```

Network:

```yml
Options:
  Storage:
    Type: MySQL
```

Local database:

```yml
Options:
  Storage:
    Type: SQLite
```

This selects the provider only for currencies whose `Settings.Type` is
`Default`. An explicit type in a currency's `setting.yml` overrides it.

## 2. Configure The Currencies

Fresh installations create Tokens, Gems, and Shards.
Tokens remains the default:

```text
plugins/BeastTokens/Currencies/Tokens/setting.yml
plugins/BeastTokens/Currencies/Gems/setting.yml
plugins/BeastTokens/Currencies/Shards/setting.yml
```

Set each display name, symbol, starting amount, max amount, decimal support,
balance format, and drops. Edit or disable Gems and Shards if the server does
not need the example economies. For server-economy prices, enable
`config.yml -> Options.Vault.Enabled` and use `Prices.Vault`. This hook adds
no currency folder or command. If no economy provider exists, follow the
[optional native provider setup](../hooks/vault-and-external-currencies.md#use-beasttokens-as-the-economy-provider)
to create a native currency explicitly and expose it through Vault.

## 3. Configure Shops

Edit:

```text
plugins/BeastTokens/shop-settings.yml
plugins/BeastTokens/Shops/Beast_Bazaar.yml
```

Use `Adventurers_Emporium.yml` and `Master_Merchant_Lab.yml` as copy
sources for advanced features. Both provide two polished pages, page-specific
rotations, animated openings, shop-level `MULTILINE` price lore, per-item
`SINGLE_LINE` overrides, and intentional custom price blocks with automatic
lore disabled.

The Emporium adds an advanced expedition page and a live Vault
purchase. Master Merchant Lab places exact two-currency, all-three,
any-two-of-three, and any-one-of-three purchases side by side, then demonstrates actions,
permissions, stock, reward data, transaction overrides, and an active
Vault-plus-Shards hybrid checkout on page 2.

## 4. Configure Drops

Edit:

```text
plugins/BeastTokens/Currencies/Tokens/Drops/
```

Drop types include mobs, mining, farming, fishing, player drops, and MythicMobs.

## 5. Reload And Validate

Run:

```text
/BeastTokensAdmin reload
/BeastTokensAdmin administration validate
```

Use validation after large shop or currency edits.
