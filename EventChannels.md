# EventChannels Documentation

A Red-Discord bot cog that automatically creates temporary text and voice channels for Discord scheduled events, with dynamic voice channel scaling and channel name customization.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Commands Reference](#commands-reference)
- [Configuration Guide](#configuration-guide)
- [Advanced Features](#advanced-features)
- [How It Works](#how-it-works)
- [Configuration Examples](#configuration-examples)
- [Troubleshooting](#troubleshooting)

## Features

### Core Features
- **Automatic Channel Creation**: Creates text and voice channels when Discord scheduled events are about to start
- **Role-Based Access Control**: Assigns event-specific roles for channel access
- **Dynamic Voice Scaling**: Creates multiple voice channels based on role member count
- **Channel Name Customization**: Supports character limits and custom truncation
- **Automatic Cleanup**: Removes channels and roles when events end or are cancelled
- **Divider Channel Support**: Organizes event channels with visual separators
- **Permission Management**: Handles channel permissions and role assignments

### Advanced Features
- **Voice Multipliers**: Create multiple voice channels dynamically based on attendance ([Learn more](EventChannels Voice Multipliers))
- **Minimum Role Requirements**: Enforce minimum attendance before creating channels
- **Whitelisted Roles**: Grant specific roles permanent access to all event channels ([Learn more](EventChannels Whitelisted Roles))
- **Custom Name Formats**: Flexible channel and role naming patterns
- **Timezone Support**: Configurable timezone for role name generation
- **Character-Based Truncation**: Smart channel name limiting

## Installation

```bash
# Add the repository
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the cog
[p]cog install asdas-cogs eventchannels

# Load the cog
[p]load eventchannels
```

## Commands Reference

All commands are subcommands of `[p]eventchannels`. You can view all available commands by running `[p]eventchannels` or `[p]help eventchannels`.

### Basic Setup

#### `[p]eventchannels setcategory <category>`
Set the category where event channels will be created.

**Example:**
```
!eventchannels setcategory Events
```

#### `[p]eventchannels settimezone <timezone>`
Set the timezone for event role matching (e.g., Europe/Amsterdam, America/New_York).

**Example:**
```
!eventchannels settimezone Europe/Amsterdam
```

#### `[p]eventchannels setcreationtime <minutes>`
Set how many minutes before event start channels are created (default: 15).

**Example:**
```
!eventchannels setcreationtime 15
```

#### `[p]eventchannels setarchiving <hours>`
Set how many hours after event start channels are archived (default: 4).

**Example:**
```
!eventchannels setarchiving 4
```

### Channel and Role Formatting

#### `[p]eventchannels setroleformat <format>`
Set the role name format pattern.

**Available placeholders:**
- `{name}` - Event name
- `{day_abbrev}` - Day abbreviation (Mon, Tue, etc.)
- `{day}` - Day number (1-31)
- `{month_abbrev}` - Month abbreviation (Jan, Feb, etc.)
- `{time}` - Time in HH:MM format

**Default:** `{name} {day_abbrev} {day}. {month_abbrev} {time}`

**Example:**
```
!eventchannels setroleformat {name} {day_abbrev} {day}. {month_abbrev} {time}
```

#### `[p]eventchannels setchannelformat <format> [space_replacer]`
Set the format for channel names. Use `{name}` for the event name and `{type}` for the channel type (text/voice).

**Default:** `{name}᲼{type}`

**Examples:**
```
!eventchannels setchannelformat {name}᲼{type}
!eventchannels setchannelformat {type}᲼{name}
!eventchannels setchannelformat {name}-{type} -
```

### Channel Name Limiting

#### `[p]eventchannels setchannelnamelimit <limit>`
Set the maximum character limit for channel names. Accepts either a number (1-100) or a character/string to truncate at.

**Numeric Limit:**
```
!eventchannels setchannelnamelimit 50
```
This limits the event name to 50 characters before adding type identifiers.

**Character-Based Limit:**
```
!eventchannels setchannelnamelimit ﹕
```
This truncates the event name at the first occurrence of "﹕" (inclusive), keeping everything up to and including that character.

**How It Works:**
- The limit applies **only** to the `{name}` portion from the event, not the entire channel name
- Type identifiers like "text" and "voice" are added after the limit is applied
- If the specified character isn't found, falls back to the numeric limit (default: 100)

**Examples:**

Event: `Sunday﹒Hero's Realm﹒POST RESET﹕10 man`
- Limit: `﹕` → Channel becomes: `Sunday﹒Hero's Realm﹒POST RESET﹕᲼text`
- Limit: `30` → Channel becomes: `Sunday﹒Hero's Realm﹒POST RE᲼text`

### Messages

#### `[p]eventchannels setannouncement <message>`
Set announcement message in event channels.

**Placeholders:** `{role}`, `{event}`, `{time}`

#### `[p]eventchannels setstartmessage <message>`
Set message posted when event starts.

#### `[p]eventchannels setarchivingwarning <message>`
Set warning message before channel archiving.

### Divider Channel

#### `[p]eventchannels setdivider <enabled> [name]`
Enable/disable divider channel and optionally set its name.

**Examples:**
```
!eventchannels setdivider true ━━━━━━━━━━━━
!eventchannels setdivider false
```

### View Settings

#### `[p]eventchannels viewsettings`
View all current event channel settings.

### Testing

#### `[p]eventchannels testchannellock`
Test the channel locking mechanism to verify bot permissions.

#### `[p]eventchannels stresstest`
Comprehensive stress test of all EventChannels features.

## Configuration Guide

### 1. Basic Setup

```bash
# Set the category
!eventchannels setcategory Events

# Set your timezone
!eventchannels settimezone Europe/Amsterdam

# Configure timing
!eventchannels setcreationtime 15  # Create channels 15 minutes before event
!eventchannels setdeletion 4       # Delete channels 4 hours after event starts
```

### 2. Channel Naming

```bash
# Set channel format
!eventchannels setchannelformat {name}᲼{type}

# Set character limit (numeric)
!eventchannels setchannelnamelimit 50

# Or use character-based truncation
!eventchannels setchannelnamelimit ﹕
```

### 3. Role Naming

```bash
# Set role format
!eventchannels setroleformat {name} {day_abbrev} {day}. {month_abbrev} {time}
```

**Result:** `Event Name Fri 27. Dec 21:00`

## Advanced Features

### Voice Channel Multipliers

Create multiple voice channels based on role member count.

**Formula:**
- Number of channels = `floor(role_members / multiplier)`, minimum 1
- User limit per channel = `multiplier + 1`

**Commands:**
- `setvoicemultiplier <keyword> <multiplier>` - Add/update voice multiplier
- `listvoicemultipliers` - List all configured multipliers
- `removevoicemultiplier <keyword>` - Remove a multiplier
- `disablevoicemultiplier` - Disable all multipliers

**Example:**
```
!eventchannels setvoicemultiplier hero 9
```

[Full Voice Multipliers Guide →](EventChannels Voice Multipliers)

### Minimum Role Requirements

Require minimum attendance before creating channels:

**Commands:**
- `setminimumroles <keyword> <count>` - Set minimum members required
- `listminimumroles` - List all requirements
- `removeminimumroles <keyword>` - Remove requirement

**Example:**
```
!eventchannels setminimumroles raid 5
```

### Whitelisted Roles

Grant specific roles permanent access to all event channels:

**Commands:**
- `addwhitelistedrole <role>` - Add role to whitelist
- `removewhitelistedrole <role>` - Remove from whitelist
- `listwhitelistedroles` - Show whitelisted roles

**Example:**
```
!eventchannels addwhitelistedrole @Staff
```

[Full Whitelisted Roles Guide →](EventChannels Whitelisted Roles)

### Channel Archiving

Preserve channels with user activity instead of deleting them.

**How It Works:**
- When scheduled for deletion, bot checks if channel contains user messages
- If messages exist, channel is moved to archive category instead of deleted
- Channel is made read-only and prefixed with `archived-`
- If no messages exist, channel is deleted normally

**Commands:**
- `setarchivecategory <category>` - Set the category for archived channels
- Leave unset to disable archiving (delete all channels normally)

**Example:**
```
!eventchannels setarchivecategory Event Archive
```

**Result:** Channels with activity are moved to "Event Archive" and renamed to `archived-event-name-text`.

### Manual Thread Linking

Link Discord forum threads to scheduled events manually.

**Command:**
- `linkthread <thread> <event_id>` - Manually link a forum thread to an event

**Use Cases:**
- Forum thread name doesn't match event name automatically
- Custom organization of event discussions
- Linking existing threads to new events

**Example:**
```
!eventchannels linkthread #my-thread 123456789
```

### Archiving Extension

Users can extend channel lifetime by reacting to archiving warnings.

**How It Works:**
- Bot posts archiving warning message before cleanup
- Users can react with ⏰ to extend channel lifespan
- Each reaction extends by configured amount (default: 4 hours)
- Prevents premature archiving of active discussions

**Default Warning Message:**
```
⚠️ These channels will be archived in 15 minutes. React with ⏰ to extend archiving by 4 hours.
```

**Configuration:**
Update archiving warning message with `setarchivingwarning` to customize extension instructions.

### Testing & Debug Commands

#### `[p]eventchannels testeventroles [role]`
Display member counts for event roles. Useful for debugging voice multipliers and minimum requirements.

**Example:**
```
!eventchannels testeventroles @RaidEvent
→ Shows current member count and how voice channels would be created
```

## How It Works

### Event Lifecycle

1. **Event Created**: Bot detects a new Discord scheduled event
2. **Pre-Event Task**: Schedules channel creation for X minutes before event start
3. **Channel Creation**: Creates text channel, voice channel(s), and role
4. **Role Assignment**: Assigns event role to interested/attending members
5. **Event Start**: Channels are active and accessible
6. **Event End**: Schedules cleanup task
7. **Cleanup**: Deletes channels and roles after event ends

### Voice Multiplier Logic

When an event name contains the configured keyword:
1. Counts members in the event role
2. Calculates: `max(1, floor(members / multiplier))`
3. Creates that many voice channels
4. Sets user limit to `multiplier + 1` on each channel
5. Numbers channels if count > 1

**Channel Naming:**
- 1 channel: `voice` (no number)
- 2+ channels: `voice 1`, `voice 2`, etc.

### Character Limit Logic

When processing event names:
1. If character-based limit is set, searches for first occurrence
2. Truncates at that character (inclusive) if found
3. Falls back to numeric limit if character not found
4. Applies limit before adding type identifiers

### Storage Format

Event data is stored per-guild:
```python
{
  "event_id": {
    "text": text_channel_id,
    "voice": [voice_channel_id_1, voice_channel_id_2, ...],
    "role": role_id
  }
}
```

### Event Listeners

- `on_scheduled_event_delete`: Cleans up channels when events are cancelled
- `on_guild_channel_delete`: Updates storage when channels are manually deleted
- `on_guild_role_delete`: Updates storage when roles are manually deleted

## Configuration Examples

### Example 1: Basic Setup
```
!eventchannels setcategory Events
!eventchannels setchannelformat {name}᲼{type}
!eventchannels setchannelnamelimit 50
```

**Event:** `Weekly Raid Night`
**Channels Created:**
- `weekly᲼raid᲼night᲼text`
- `weekly᲼raid᲼night᲼voice`

### Example 2: Character-Based Limiting
```
!eventchannels setchannelnamelimit ﹕
```

**Event:** `Sunday﹒Hero's Realm﹒POST RESET﹕10 man`
**Channels Created:**
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼text`
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼voice`

### Example 3: Voice Multiplier (Small Group)
```
!eventchannels setvoicemultiplier raid 9
```

**Event:** `Weekly Raid Night` (role has 8 members)
**Calculation:** `8 / 9 = 0.88` → 1 channel
**Channels Created:**
- `weekly᲼raid᲼night᲼text`
- `weekly᲼raid᲼night᲼voice` (limit: 10 users)

### Example 4: Voice Multiplier (Medium Group)
```
!eventchannels setvoicemultiplier raid 9
```

**Event:** `Weekly Raid Night` (role has 25 members)
**Calculation:** `25 / 9 = 2.77` → 2 channels
**Channels Created:**
- `weekly᲼raid᲼night᲼text`
- `weekly᲼raid᲼night᲼voice 1` (limit: 10 users)
- `weekly᲼raid᲼night᲼voice 2` (limit: 10 users)

### Example 5: Voice Multiplier (Large Group)
```
!eventchannels setvoicemultiplier pvp 4
```

**Event:** `PvP Tournament` (role has 23 members)
**Calculation:** `23 / 4 = 5.75` → 5 channels
**Channels Created:**
- `pvp᲼tournament᲼text`
- `pvp᲼tournament᲼voice 1` (limit: 5 users)
- `pvp᲼tournament᲼voice 2` (limit: 5 users)
- `pvp᲼tournament᲼voice 3` (limit: 5 users)
- `pvp᲼tournament᲼voice 4` (limit: 5 users)
- `pvp᲼tournament᲼voice 5` (limit: 5 users)

### Example 6: Combined Features
```
!eventchannels setchannelnamelimit ﹕
!eventchannels setvoicemultiplier hero 9
```

**Event:** `Sunday﹒Hero's Realm﹒POST RESET﹕10 man` (role has 40 members)
**Calculation:** `40 / 9 = 4.44` → 4 channels
**Channels Created:**
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼text`
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼voice 1` (limit: 10 users)
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼voice 2` (limit: 10 users)
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼voice 3` (limit: 10 users)
- `sunday﹒hero's᲼realm﹒post᲼reset﹕᲼voice 4` (limit: 10 users)

## Troubleshooting

### Channels Not Being Created

**Possible Causes:**
- Bot lacks permissions to create channels and roles
- Event category not set
- Event is scheduled in the past
- Bot cannot view scheduled events

**Solutions:**
- Verify bot has `Manage Channels` and `Manage Roles` permissions
- Check category: `[p]eventchannels viewsettings`
- Ensure event is scheduled for the future
- Check bot has permission to view scheduled events

### Voice Multiplier Not Working

**Possible Causes:**
- Event name doesn't contain the configured keyword
- Event role has no members
- Multiplier out of range (1-99)

**Solutions:**
- Event name must contain keyword (case-insensitive)
- Check configuration: `[p]eventchannels viewsettings`
- Verify event role has members assigned
- Ensure multiplier is between 1-99

### Channel Name Too Long

**Possible Causes:**
- Discord limits channel names to 100 characters
- Event name is very long

**Solutions:**
- Use `[p]eventchannels setchannelnamelimit 50` to reduce length
- Consider using shorter channel format
- Use character-based limiting for consistent truncation

### Permissions Issues

**Required Permissions:**

Bot needs these permissions in the event category:
- Manage Channels
- Manage Roles
- View Channels
- Send Messages
- Connect to Voice

**Role Hierarchy:**
- Bot's role must be above event roles in server settings

## Technical Details

### Backward Compatibility

The cog supports both old storage format (single voice channel ID) and new format (list of voice channel IDs) for seamless upgrades.

### Permissions System

**Event Channels:**
- `@everyone`: Hidden (view_channel = False)
- `Bot`: Full access
- `Event Role`: Full access (view, send, connect, speak)
- `Whitelisted Roles`: Full access

**Divider Channel:**
- `@everyone`: Hidden
- `Bot`: View only
- `Event Roles`: View only
- `Whitelisted Roles`: View only

## See Also

- [Voice Multipliers Guide](EventChannels Voice Multipliers)
- [Whitelisted Roles Guide](EventChannels Whitelisted Roles)
- [Home](Home)
