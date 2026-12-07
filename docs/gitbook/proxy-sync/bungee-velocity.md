# BungeeCord And Velocity

Install the matching BeastTokens proxy module on your proxy.

## Installation and Files

Place `BeastTokensProxy-4.3.17.jar` in the proxy's `plugins/` folder. Start the
proxy once to generate its files, then stop it before configuring the first
connection. Install the matching BeastTokens release on every participating
Spigot/Paper backend, with its required BeastLib dependency.

The proxy loads these administrator files:

| Platform | Main configuration |
| --- | --- |
| BungeeCord | `plugins/BeastTokensProxy/config.yml` |
| Velocity | `plugins/beasttokensvelocity/config.yml` |

`messages.yml`, `Currencies.yml`, and `usermap.csv` use the same platform data
folder. `Currencies.yml` holds the proxy currency registry, separately from the
administrator configuration. The JAR resource named `bconfig.yml` is the
template for `config.yml`.

When upgrading an older Bungee installation that kept `bconfig.yml` or a
`plugins/BeastTokensBungee/` data folder, stop the proxy and copy the wanted
settings into the current `plugins/BeastTokensProxy/config.yml`. Preserve any
existing messages, currency registry, and user map in the current data folder.
The current loader reads `config.yml`; it does not automatically copy another
plugin folder or load an old disk file named `bconfig.yml`.

## Proxy Build Requirements

The matching BeastTokensProxy release is `4.3.17`. Its Velocity module compiles
against `com.velocitypowered:velocity-api:4.2.1-SNAPSHOT` with Java release `25`.
Run the Velocity proxy on Java 25 or newer. Maven compilation uses the Velocity
API annotation processor to generate the required `velocity-plugin.json`
metadata.

The BungeeCord module uses `net.md-5:bungeecord-api:26.1-R0.1-SNAPSHOT`, refreshed
from the official Central snapshot repository. The API coordinate is unchanged.

## Proxy Connection Settings

Configure the proxy's `config.yml`:

```yml
Options:
  ProxySync:
    Enabled: true
    Ip: "0.0.0.0"
    Port: 5026
  MySQL:
    Enabled: true
    Host: "db.internal"
    Port: 3306
    Database: "BeastTokens"
    User: "beasttokens"
    Password: "replace-with-your-database-password"
    UseSSL: false
```

On the proxy, `Options.ProxySync.Ip` is a listening/bind address. Omitting it or
leaving it blank listens on all proxy interfaces. Bind to `127.0.0.1` only when
every backend connects from the same machine. Match port `5026` with each
backend and allow this socket port only between the proxy and those backends.
See [Backend connection and shared storage](overview.md#spigot-config) for the
client settings.

Use the same shared MySQL database as the backend currencies when the proxy
needs direct MySQL features, including its economy web panel. Setting proxy
`Options.MySQL.Enabled: false` disables its own database connection while
keeping the enabled ProxySync socket running. Backend MySQL settings and shared
currency tables remain the source of synchronized balances.

After later proxy configuration edits, run `/BTP reload` or restart the proxy.
Apply backend edits with `/bta reload` or restart each backend.

## Proxy Commands

Proxy admin command names:

```text
/BeastTokensProxy
/BTP
/BeastTokenProxy
```

Common command format:

```text
/BTP add <player> <amount> [currency_id] [-s]
/BTP remove <player> <amount> [currency_id] [-s]
/BTP set <player> <amount> [currency_id] [-s]
/BTP balance <player> [currency_id]
```

Examples:

```text
/BTP add Steve 100 Tokens
/BTP remove Steve 25 Gems -s
/BTP set Steve 500 Shards
/BTP balance Steve Tokens
/BTP currencies
/BTP currency info Tokens
/BTP shopweb status
/BTP debug status
/BTP reload
```

Omit `currency_id` to use the selected backend's default currency. `-s` requests
a silent balance edit. Balance edits and lookups are forwarded to a connected
backend, so at least one backend must be connected to ProxySync. Player names
resolve from online proxy players or the saved user map; UUID input is also
supported.

Proxy admin permissions:

```text
BeastTokens.Admin
BeastTokens.admin
BeastTokens.Proxy.Admin
```

Any one of these permissions grants proxy administration; the proxy console is
also allowed. Configure extra root aliases under `Options.ProxyCommand.Aliases`.

Use the proxy command when the player can be online on another backend server.

## Optional WebInterfaceProxy

The proxy web panel can link to registered backend web editors and provide
proxy economy tools. Its defaults in the proxy `config.yml` are:

```yml
Options:
  WebInterfaceProxy:
    Enabled: false
    Ip: "127.0.0.1"
    Port: 8760
    PublicAddress: ""
    Username: "admin"
    Password: ""
    SessionMinutes: 720
    AutoLoginLinks: false
    Theme: "ocean"
```

Set a strong password before enabling the panel and keep the loopback bind
unless access is protected by a trusted reverse proxy or firewall. Startup
requires a configured username/password login or `AutoLoginLinks: true`; the
default blank password and disabled auto-login links do not permit it to start.
Auto-login URLs carry temporary administrator sessions, so share them only with
authorized staff.

Set `PublicAddress` to the browser-facing URL when using HTTPS, a reverse proxy,
a different public host, or a non-default port. It changes the advertised URL;
it does not change the listening address. Apply settings with `/BTP reload`,
then use `/BTP shopweb`, `/BTP shopweb status`, `/BTP shopweb start`, or
`/BTP shopweb stop`. Backend editors must have their own web interface enabled
to appear as usable editor links. See the [Back To Proxy button](overview.md#webinterfaceproxy-button).
