# Requirements And Permissions

Shop items can require or block permissions.

## Required Permission

```yml
permission_blocked_item:
  Material: BARRIER
  Slot: 32
  Permission: "beasttokens.shop.ultimate.vip"
  Buy:
    Price: 10
```

Players must have the permission to use the item.

## Declined Permission

```yml
DeclinedPermission: "beasttokens.shop.ultimate.blocked"
```

If a player has the declined permission, access is explicitly blocked.

## Shop Permission

Shop access can also be controlled with:

```text
BeastTokens.Shop.<ShopName>
```

The shop list menu can hide shops players cannot use when:

```yml
Menu:
  Filters:
    RequirePermission: true
```
