# Proxy Sync

ProxySync connects Spigot servers through a BungeeCord or Velocity proxy module.

It is used by:

- MySQL currency balance updates.
- MySQL shop stock limit cache updates.
- MySQL rotating shop cache updates.
- Spigot web editor links back to WebInterfaceProxy.
- Proxy admin commands.

## Spigot Config

Configure each backend's `plugins/BeastTokens/config.yml` with the reachable
proxy host. In this example the proxy's private address is `10.0.0.10`:

```yml
Options:
  ProxySync:
    Enabled: true
    Server: ""
    Ip: "10.0.0.10"
    Port: 5026
    ProxyWebAddress: ""
```

The backend's `Options.ProxySync.Ip` is a connection target. Use the proxy's
reachable IP or hostname; use `127.0.0.1` when the proxy is on the same machine.
`0.0.0.0` is a proxy bind address and should not be used as the backend's remote
target. On the proxy, enable its socket listener and match the port. See
[Proxy connection settings](bungee-velocity.md#proxy-connection-settings) for
the proxy configuration paths and example.

`Server` can be left blank to let the proxy resolve the backend server from its
configured address. If discovery cannot match the connection, set it to the
exact backend name from the proxy's server configuration, such as `survival`.

Apply backend changes with `/bta reload` or a server restart. Run matching
BeastTokens/BeastTokensProxy releases across the proxy and all participating
backends.

`ProxyWebAddress` is optional. Leave it blank for the normal setup. If the direct Spigot web editor cannot discover the proxy web panel through ProxySync, it falls back to `http://<proxy host>:8760/`. Set this value only when WebInterfaceProxy uses a different public host, reverse proxy, HTTPS URL, or non-default port.

### Shared MySQL Storage

For a shared currency balance, all participating backends need that currency
configured as `Settings.Type: MySQL` in
`Currencies/<CurrencyId>/setting.yml`, using the same database and currency table.
Use matching currency ids across the network. The main
`config.yml -> Options.Storage.Type: MySQL` is a fallback for currencies with
`Settings.Type: Default` or no explicit type; it does not override an explicit
`File` currency.

Configure the matching database connection in `config.yml -> Options.MySQL`,
or the currency's own MySQL settings when it overrides the global connection.
See [Currency Storage Types](../currencies/storage-types.md) for the provider
and per-currency connection options.
ProxySync delivers balance/cache update notifications; the shared MySQL data
provides the shared stored balances. Merely enabling ProxySync does not turn
separate File or SQLite wallets into one network balance.

Proxy `Options.MySQL.Enabled` controls the proxy's own database access. Its
enabled ProxySync socket remains available when this database option is
`false`. MySQL shop stock and rotations likewise require their matching shared
storage settings; File-backed shop state remains local.

## Startup Behavior

BeastTokens creates and migrates MySQL tables before opening the ProxySync connection. ProxySync starts only after the token manager, shop manager, and shop file services are assigned, so an immediate connection, failure message, or incoming proxy packet cannot observe partially initialized shop services.

Placeholder formatting is also lifecycle-safe: if a real `%shoplist%` message is formatted during some other early-startup path, it resolves to an empty value until the shop manager is available. Normal visible-shop filtering resumes after shop initialization.

## WebInterfaceProxy Button

When `Options.ProxySync.Enabled` is true on Spigot and `Options.WebInterfaceProxy.Enabled` is true and running on the proxy, the direct Spigot web editor can show a `Back To Proxy` button in the top-left corner.

The button is loaded through the authenticated Spigot web editor API. The Spigot editor first asks the connected proxy for the current WebInterfaceProxy URL. That live proxy answer is preferred because it can include a temporary auto-login session when proxy `AutoLoginLinks` is enabled.

If the live proxy answer is not available, the Spigot editor still shows the button when `Options.ProxySync.Enabled` is true by using `Options.ProxySync.ProxyWebAddress` or the fallback `http://<proxy host>:8760/`. This keeps the button available even if the running proxy jar has not yet been updated with the latest web URL response packet.

The button is hidden when:

- The Spigot editor is already embedded inside WebInterfaceProxy.
- ProxySync is disabled.
- No proxy web URL can be built.

If proxy `AutoLoginLinks` is enabled and the proxy answers the live request, the returned link can include a temporary proxy session. Otherwise the button opens the proxy login page.

## Storage Note

File-backed stock limits and rotating shops do not require ProxySync.

MySQL-backed systems remain safe if ProxySync is disconnected because polling can recover missed updates.
