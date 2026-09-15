# MCWhitelist

> Whitelist players on a Minecraft server via RCON using `/easywhitelist`

## Overview

MCWhitelist is a Red-Discord bot cog that allows server administrators to manage their Minecraft Java Edition server's whitelist directly from Discord. It uses the RCON protocol to send commands to the Minecraft server, specifically supporting the `/easywhitelist` plugin commands.

**Key Features:**
- Add players to the whitelist with `!mcwhitelist <player>`
- Remove players from the whitelist with `!mcwhitelist remove <player>`
- Secure RCON configuration (host, port, password)
- Admin-only access control
- Real-time server response feedback

## Installation

```
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs
[p]cog install asdas-cogs mcwhitelist
[p]load mcwhitelist
```

## Quick Start

1. **Configure RCON Host:**
   ```
   [p]mcset host 123.45.67.89
   ```

2. **Configure RCON Port:** (Default is 25575)
   ```
   [p]mcset port 25575
   ```

3. **Configure RCON Password:**
   ```
   [p]mcset password your_secure_password
   ```

4. **Verify Settings:**
   ```
   [p]mcset settings
   ```

5. **Whitelist a Player:**
   ```
   [p]mcwhitelist MinecraftPlayerName
   ```

## Commands

All commands require `Manage Guild` permissions or Admin status.

| Command | Description | Usage |
|---------|-------------|-------|
| `mcwhitelist` | Add a player to the Minecraft whitelist. | `[p]mcwhitelist <player>` |
| `remove` | Remove a player from the Minecraft whitelist. | `[p]mcwhitelist remove <player>` |
| `bedrock` | Add a Bedrock player to the Minecraft whitelist. | `[p]mcwhitelist bedrock <player>` |
| `removebedrock` | Remove a Bedrock player from the Minecraft whitelist. | `[p]mcwhitelist removebedrock <player>` |
| `list` | List all whitelisted players. | `[p]mcwhitelist list` |
| `mcset` | Configure Minecraft RCON settings. | `[p]mcset` |
| `host` | Set the RCON server host. | `[p]mcset host <host>` |
| `port` | Set the RCON server port. | `[p]mcset port <port>` |
| `password` | Set the RCON server password. | `[p]mcset password <password>` |
| `javaprefix` | Set the prefix for Java players. | `[p]mcset javaprefix <prefix>` |
| `bedrockprefix` | Set the prefix for Bedrock players. | `[p]mcset bedrockprefix <prefix>` |
| `settings` | Show current RCON settings. | `[p]mcset settings` |

## Command Details

#### `[p]mcwhitelist <player>`
Sends `/easywhitelist add <player>` to the Minecraft server via RCON.
The bot will display the server's response to confirm if the player was successfully added.

#### `[p]mcwhitelist remove <player>`
Sends `/easywhitelist remove <player>` to the Minecraft server via RCON.
The bot will display the server's response to confirm if the player was successfully removed.

#### `[p]mcset password <password>`
Sets the RCON password. For security, the bot will attempt to delete the message containing the password immediately after processing it.

## Troubleshooting

### Connection Errors
**Error:** `Could not connect to RCON server at <host>:<port>.`
**Solutions:**
- Verify the IP address/host and port are correct in `[p]mcset settings`.
- Ensure RCON is enabled in your Minecraft server's `server.properties` file:
  ```properties
  enable-rcon=true
  rcon.port=25575
  rcon.password=your_password
  ```
- Check if your server's firewall allows incoming connections on the RCON port.
- If the bot and Minecraft server are on the same machine, try using `127.0.0.1` as the host.

### Authentication Errors
**Error:** `Incorrect RCON password.`
**Solutions:**
- Re-set the password using `[p]mcset password`.
- Ensure the password in `server.properties` matches exactly.

### Plugin Errors
**Error:** `Server response: Unknown or incomplete command`
**Solutions:**
- Ensure you have the [EasyWhitelist](https://www.spigotmc.org/resources/easywhitelist.6528/) plugin installed on your Minecraft server.
- This cog specifically uses `/easywhitelist` commands. If you use a different whitelist plugin, this cog may not be compatible without modification.

## Required Permissions

- **User:** Requires `Manage Guild` permissions or Admin status.
- **Bot:** No special Discord permissions required.

## Data Storage

Per the end user data statement: **This cog does not store any end user data.**
It only stores the RCON configuration (host, port, and password) for the server.

## Dependencies

- [aio-mc-rcon](https://pypi.org/project/aio-mc-rcon/): Used for asynchronous RCON communication.

## Support

For issues or questions:
- GitHub Issues: https://github.com/adapdoaosdaoda/asdas-cogs/issues
- Repository: https://github.com/adapdoaosdaoda/asdas-cogs
