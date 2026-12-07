# First Install

## Requirements

- A Spigot or Paper based Minecraft server. The main startup version check accepts versions through Minecraft 26.3.
- PlaceholderAPI if you want BeastTokens placeholders in scoreboards, holograms, menus, or other plugins.
- Vault only if you use Vault economy features.
- BeastLib 1.7.5 for this build.
- BeastWithdraw if you want player withdraw notes through the withdraw command.

## Install Steps

1. Stop the server.
2. Place the BeastTokens jar in the server `plugins/` folder.
3. Install optional hook plugins that you plan to use.
4. Start the server once so BeastTokens can generate files.
5. Stop the server again before editing the first setup.
6. Edit `plugins/BeastTokens/config.yml`.
7. Edit the default economy at `plugins/BeastTokens/Currencies/Tokens/setting.yml`.
8. Edit or disable the Gems example economy at `plugins/BeastTokens/Currencies/Gems/setting.yml`.
9. Edit or disable the Shards example economy at `plugins/BeastTokens/Currencies/Shards/setting.yml`.
10. Set `config.yml -> Options.Vault.Enabled` for the optional Vault shop hook. It uses the existing server economy without creating a Money or Vault currency folder.
11. Start the server and run `/BeastTokensAdmin reload` after later config changes.

## Generated Files

Important generated folders:

| Path | Purpose |
| --- | --- |
| `plugins/BeastTokens/config.yml` | Main storage, language, proxy, web editor, and safety settings. |
| `plugins/BeastTokens/Currencies/Tokens/setting.yml` | Default Tokens economy settings. |
| `plugins/BeastTokens/Currencies/Gems/setting.yml` | Secondary Gems example economy created on a fresh install. |
| `plugins/BeastTokens/Currencies/Shards/setting.yml` | Third Shards example economy created on a fresh install. |
| `plugins/BeastTokens/Currencies/<CurrencyId>/Drops/` | Per-currency drop settings. |
| `plugins/BeastTokens/Shops/` | Shop files. |
| `plugins/BeastTokens/Menus/` | GUI menu layouts. |
| `plugins/BeastTokens/shop-settings.yml` | Global shop settings. |
| `plugins/BeastTokens/Lang/<locale>.yml` | Messages. |
