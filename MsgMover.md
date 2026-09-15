# MsgMover

Message copying and relaying utilities for Discord channels using webhooks to preserve author identity and rich content.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Configuration](#⚙️-configuration)
- [See Also](#🔗-see-also)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the MsgMover cog
[p]cog install asdas-cogs msgmover

# Load the cog
[p]load msgmover

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

**Copy message history:**
```
[p]msgcopy #old-channel #new-channel 100
```

**Set up message relay:**
```
[p]msgrelay add #announcements #public-news
→ Bot asks: "Forward images as links?" [Click Yes/No]
→ Bot asks: "Use user profiles?" [Click Yes/No]
→ Relay created!
```

## 📦 Features

### 🔹 Message Copying

One-time historical message transfer between channels.

**How It Works:**
- Retrieves specified number of messages from source channel (oldest first)
- Copies messages to destination channel using webhooks
- Preserves author names, avatars, and content
- Maintains embeds, attachments, and stickers

**Use Cases:**
- Archive old channels
- Migrate channel history to new location
- Create backups of important conversations

**Example:**
```
[p]msgcopy #general #archive 50 1
→ Copies 50 messages from #general to #archive
→ Skips 1 most recent message (the command itself)
```

### 🔹 Message Relaying

Continuous forwarding of new messages from one channel to another.

**How It Works:**
- Creates a "portal" between channels
- Automatically forwards all new messages
- Uses webhooks to mimic original sender
- Supports edit/delete mirroring within timer window
- Prevents infinite loops in bidirectional setups

**Use Cases:**
- Bridge announcements across servers
- Create public logs of staff decisions
- Mirror content between channels automatically

**Example Setup:**
```
[p]msgrelay add #staff-announcements #public-news
```

Messages in #staff-announcements automatically appear in #public-news with original author identity preserved.

### 🔹 Rich Content Preservation

Maintains Discord's rich content features during copy/relay.

**Supported Content:**
- **Attachments**: Links or re-uploaded files
- **Embeds**: Preserved completely
- **Replies**: Indicated in forwarded message
- **Stickers**: Forwarded as URLs or names
- **Author Identity**: Username and avatar via webhooks

**Attachment Handling:**
- **Links mode** (default): Attach as URLs (instant, no file size limits)
- **Re-upload mode**: Download and re-upload (slower, subject to Discord limits)

### 🔹 Edit & Delete Mirroring

Changes to source messages are reflected in destination (within timer window).

**How It Works:**
- After relaying a message, bot watches the source for changes
- If edited within timer window (default 20s), updates destination
- If deleted within timer window, deletes from destination
- Timer prevents indefinite message tracking

**Configuration:**
```
[p]msgrelay settimer 30
→ Watch messages for 30 seconds after forwarding

[p]msgrelay settimer 0
→ Disable edit/delete mirroring completely
```

### 🔹 Cross-Server Support

Relay messages to channels in different servers using webhook URLs.

**How It Works:**
1. Create a webhook in destination server/channel
2. Copy the webhook URL
3. Use webhook URL as destination in relay command

**Example:**
```
[p]msgrelay add #local-channel https://discord.com/api/webhooks/...
```

## 📝 Commands

### 🔹 Copying Commands

**Required Permission:** Manage Messages

| Command | Description | Usage |
|---------|-------------|-------|
| `msgcopy <from> <to> <max> [skip]` | Copy message history | `[p]msgcopy #old #new 100 1` |
| `msgcount` | Count messages since reference | Reply to message: `[p]msgcount` |

**Parameters:**
- `from`: Source channel to copy from
- `to`: Destination channel (mention) or webhook URL
- `max`: Number of messages to retrieve
- `skip`: Number of recent messages to ignore (optional, default 0)

### 🔹 Relaying Commands

**Required Permission:** Administrator

| Command | Description | Usage |
|---------|-------------|-------|
| `msgrelay add <from> <to>` | Create new relay (interactive) | `[p]msgrelay add #source #dest` |
| `msgrelay settings` | List all active relays | `[p]msgrelay settings` |
| `msgrelay edit <from> <index> <to>` | Edit existing relay | `[p]msgrelay edit #source 1 #new-dest` |
| `msgrelay delete <from> <index>` | Remove relay | `[p]msgrelay delete #source 1` |
| `msgrelay settimer <seconds>` | Set edit/delete watch timer | `[p]msgrelay settimer 30` |

**Delete Special Cases:**
```
[p]msgrelay delete #source 0
→ Removes ALL relays from #source
```

## ⚙️ Configuration

### 🔹 Relay Setup (Interactive)

When creating a relay with `[p]msgrelay add`, the bot asks two configuration questions via reaction buttons:

**1. Attachment Handling**
- **Yes (Link)**: Send attachments as URLs (default, recommended)
  - Instant forwarding
  - No file size limits
  - Original files hosted by Discord
- **No (Re-upload)**: Download and re-upload files
  - Subject to Discord file size limits
  - Slower processing
  - Files re-hosted in destination server

**2. User Profiles**
- **Yes (Mimic)**: Webhook uses original sender's username and avatar (default)
  - Messages appear to come from original author
  - Native Discord feel
- **No (Webhook Default)**: Use webhook's default name/avatar
  - All messages appear from webhook
  - Less personal but simpler

### 🔹 Global Settings

**Relay Timer:**
- **Default**: 20 seconds
- **Purpose**: How long to watch messages for edits/deletes after forwarding
- **Configuration**: `[p]msgrelay settimer <seconds>`
- **Disable**: Set to `0` to turn off edit/delete mirroring

### 🔹 Relay Management

**View Active Relays:**
```
[p]msgrelay settings
```

Shows:
- List of all relays in the server
- Source and destination channels
- Index numbers for editing/deleting
- Current relay timer setting
- ⚠️ **Warning**: Displays webhook URLs (sensitive)

**Edit Existing Relay:**
```
[p]msgrelay settings
→ Shows: "0. #announcements → #public-news"

[p]msgrelay edit #announcements 0 #new-destination
```

**Remove Relay:**
```
[p]msgrelay delete #announcements 0
→ Removes first relay from #announcements

[p]msgrelay delete #announcements 0
→ (If index is 0) Removes ALL relays from #announcements
```

## 🔐 Permissions Required

**Bot Permissions:**
- Manage Webhooks (required for relay functionality)
- Send Messages
- Embed Links
- Attach Files (if re-uploading attachments)

**User Permissions:**
- Manage Messages (for `msgcopy`)
- Administrator (for `msgrelay` commands)

## ⚠️ Important Notes

**Loop Prevention:**
- Bot automatically ignores messages sent by its own relays
- Safe to create bidirectional relays (A→B and B→A)

**Webhook URLs:**
- `[p]msgrelay settings` displays webhook URLs
- These URLs are sensitive and should be kept private
- Anyone with a webhook URL can send messages to that channel

**Message Limits:**
- `msgcopy` retrieves messages oldest-first from history
- Use `skip` parameter to skip recent messages (like the command itself)
- Large history copies may take time

## 🔗 See Also

- [Home](Home)
- [GitHub Repository](https://github.com/adapdoaosdaoda/asdas-cogs)
