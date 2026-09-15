# BorkedSince

> Track days since last bot crash in About Me

## Overview

The BorkedSince cog tracks the number of days since your bot last crashed and displays this statistic in the bot's "About Me" section (profile description). It provides automatic crash detection, historical tracking of uptime streaks, and a safety net for false positives.

**Key Features:**
- Automatic crash detection on bot restarts
- Updates bot's About Me with current uptime streak
- Tracks longest streak and crash history
- Customizable bio text and counter prefix
- Undo command for false crash detections
- Bio length validation to prevent truncation

## Installation

```
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs
[p]cog install asdas-cogs borkedsince
[p]load borkedsince
```

## Quick Start

1. Set your base bio text:
   ```
   [p]borkedsince setbio Serving Discord servers since 2024!
   ```

2. (Optional) Customize the counter prefix:
   ```
   [p]borkedsince settext Last borked:
   ```

3. Enable the tracker:
   ```
   [p]borkedsince enable
   ```

Your bot's profile will now automatically update with the uptime counter.

## Commands

All commands require bot owner permission.

**Base command:** `[p]borkedsince` or `[p]bs`

| Command | Arguments | Description |
|---------|-----------|-------------|
| `[p]borkedsince enable` | - | Enable tracker and automatic bio updates |
| `[p]borkedsince disable` | - | Disable bio updates (tracking continues) |
| `[p]borkedsince setbio` | `<text>` | Set the base bio text |
| `[p]borkedsince settext` | `<text>` | Set the counter prefix (default: "Last borked:") |
| `[p]borkedsince info` | - | Show current status and statistics |
| `[p]borkedsince history` | `[limit]` | Show longest streaks (default: 10, max: 50) |
| `[p]borkedsince recent` | `[limit]` | Show recent crashes chronologically |
| `[p]borkedsince reset` | `[reason]` | Manually reset counter to 0 |
| `[p]borkedsince undo` | - | Restore counter before last reset |
| `[p]borkedsince checkbio` | - | Validate bio length for large day counts |
| `[p]borkedsince updatenow` | - | Force immediate bio update |
| `[p]borkedsince increment` | - | Manually add 1 day (for testing) |

### Command Details

#### `[p]borkedsince setbio <text>`
Set the main text that appears in your bot's About Me. The counter suffix will be automatically added.

**Example:**
```
[p]borkedsince setbio A helpful bot for your Discord server!
```

**Result:** `A helpful bot for your Discord server!\nLast borked: 5 days`

**Note:** The cog will validate that your bio is short enough to accommodate large day counts (10,000+ days).

#### `[p]borkedsince settext <text>`
Customize the prefix text that appears before the day count.

**Examples:**
```
[p]borkedsince settext Days without incident:
[p]borkedsince settext Uptime streak:
[p]borkedsince settext Last crash:
```

#### `[p]borkedsince reset [reason]`
Manually reset the counter to 0. Useful after fixing a bug or testing changes.

**Example:**
```
[p]borkedsince reset Fixed memory leak in event handler
```

The previous state is saved and can be restored with `[p]borkedsince undo`.

#### `[p]borkedsince undo`
Restore the counter to its state before the last reset (automatic or manual). Use this if the cog falsely detected a crash.

**Example scenario:**
```
# Bot was intentionally restarted, but cog detected it as a crash
[p]borkedsince undo
✅ Counter restored to previous state!
**Restored streak:** 42 days
```

#### `[p]borkedsince history [limit]`
Show your top longest uptime streaks.

**Example:**
```
[p]borkedsince history 5
```

Displays the 5 longest streaks before crashes, with medals for top 3.

#### `[p]borkedsince recent [limit]`
Show the most recent crashes in chronological order (newest first).

**Arguments:**
- `limit`: Number of entries to show (default: 10, max: 50)

**Example:**
```
[p]borkedsince recent 5
```

Shows the 5 most recent crashes with timestamps and streak lengths.

#### `[p]borkedsince updatenow`
Manually trigger an immediate update of the bot's bio. Useful if you want to force a refresh without waiting for the next daily interval or if a previous update failed.

**Example:**
```
[p]borkedsince updatenow
```

#### `[p]borkedsince increment`
Manually increment the counter by 1 day. This is primarily useful for testing purposes or manual adjustments if the automated tracking missed a day.

**Example:**
```
[p]borkedsince increment
```

#### `[p]borkedsince checkbio`
Validate that your base bio will fit correctly even at 10,000+ days.

Returns a preview of how your bio will look with large day counts and warns if truncation may occur.

## How It Works

### Automatic Crash Detection

The cog uses a "clean shutdown" flag to detect crashes:

1. When the cog unloads cleanly (bot shutdown, cog reload), it sets `clean_shutdown = True`
2. On startup, the cog checks this flag:
   - **Flag is False** → Bot crashed! Record streak, reset counter to 0
   - **Flag is True** → Clean restart, continue counting

This means:
- **Intentional restarts** (e.g., `[p]restart`) don't reset the counter
- **Actual crashes** (power loss, errors) reset the counter
- **False positives** can be fixed with `[p]borkedsince undo`

### Daily Updates

The cog checks every 24 hours (configurable) to increment the counter. Days are calculated based on actual time elapsed, so even if your bot is offline for multiple days, it will catch up on restart.

### Bio Format

The bot's profile description is formatted as:
```
[Your base bio]
[Prefix text] [X,XXX] day(s)
```

Example:
```
Serving Discord communities with custom commands!
Last borked: 128 days
```

**Note:** Discord limits profile descriptions to 190 characters. The cog validates this and warns you if your base bio is too long.

## Configuration

The cog stores global (bot-wide) configuration:

| Setting | Default | Description |
|---------|---------|-------------|
| `base_bio` | `""` | Main bio text |
| `last_borked_text` | `"Last borked:"` | Counter prefix |
| `enabled` | `false` | Whether bio updates are active |
| `update_interval` | `86400` | Seconds between checks (24 hours) |

## Statistics Tracked

The cog maintains these statistics:

- **Current streak**: Days since last crash
- **Longest streak**: Best uptime record ever
- **Total crashes**: Lifetime crash count
- **Crash history**: Last 100 crashes with timestamps and streak lengths

View with `[p]borkedsince info`.

## Usage Examples

### Basic Setup
```
[p]borkedsince setbio A multipurpose bot for your server!
[p]borkedsince enable
```

### Custom Prefix
```
[p]borkedsince setbio Powered by Red-Discord Bot
[p]borkedsince settext Days without an oopsie:
[p]borkedsince enable
```

### After Fixing a Bug
```
[p]borkedsince reset Fixed database connection issue
```

### Check Statistics
```
[p]borkedsince info
[p]borkedsince history
```

### Undo False Detection
```
# Bot restarted for maintenance, but cog thinks it crashed
[p]borkedsince undo
```

## Troubleshooting

### Counter resets unexpectedly
**Cause:** The cog detected an unclean shutdown (crash).

**Solutions:**
- If this was a false positive (e.g., force-killed process during maintenance), use `[p]borkedsince undo` to restore the counter
- Ensure you properly shut down the bot with `[p]shutdown` instead of killing the process
- Check bot logs for actual errors that may have caused a crash

### Bio not updating
**Cause:** May be disabled, or Discord API rate limiting.

**Solutions:**
- Check status: `[p]borkedsince info`
- Ensure enabled: `[p]borkedsince enable`
- Force update: `[p]borkedsince updatenow`
- If rate limited, wait a few minutes and try again

### Bio text truncated
**Cause:** Your base bio + counter exceeds 190 characters.

**Solution:**
- Check: `[p]borkedsince checkbio`
- Reduce base bio length or shorten the prefix text
- Remember that the day count grows (e.g., "10,000 days" is longer than "5 days")

### Undo doesn't work
**Cause:** No previous state saved, or undo already used.

**Explanation:** The undo feature only stores the most recent reset. If you reset twice, you can only undo the second reset. The first reset's state is lost.

## Required Permissions

**Bot Owner:** All commands require bot owner permission.

**Bot Permissions:** No special Discord permissions required. The bot automatically has permission to edit its own profile.

## Data Storage

Per the end user data statement: **This cog does not store any end user data.**

The cog only stores global bot statistics:
- Current uptime streak
- Crash history (timestamps and streak lengths)
- Configuration (bio text, settings)

No guild-specific or user-specific data is collected.

## Dependencies

No external dependencies. Uses only Red-Discord Bot core libraries.

## Tips

- **Start fresh:** If you want to track uptime from a specific point, use `[p]borkedsince reset Starting fresh after major refactor!`
- **Share your streak:** Use `[p]borkedsince info` to create an embed showing your uptime stats
- **Be proactive:** Use `[p]borkedsince checkbio` before your counter reaches 1,000+ days to ensure proper display
- **Keep history:** The cog stores your last 100 crashes, perfect for tracking improvement over time

## Support

For issues or questions:
- GitHub Issues: https://github.com/adapdoaosdaoda/asdas-cogs/issues
- Repository: https://github.com/adapdoaosdaoda/asdas-cogs

## See Also

- `[p]uptime` (Red core command) - Shows bot uptime for current session
- `[p]serverinfo` - Shows server uptime
