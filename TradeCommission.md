# TradeCommission

Weekly game information system for Where Winds Meet with interactive dropdown menus, scheduled notifications, and customizable options.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Scheduled Notifications](#⏰-scheduled-notifications)
- [Configuration](#⚙️-configuration)
- [See Also](#🔗-see-also)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the cog
[p]cog install asdas-cogs tradecommission

# Load the cog
[p]load tradecommission
```

### 🔸 Basic Setup

**1. Add trade options (global):**
```
[p]tc setoption 🔥 "Silk Road" Trade route with 20% bonus on silk
[p]tc setoption 💎 "Tea Trade" Premium tea trading with double rewards
[p]tc setoption ⚔️ "Spice Markets" Special spice market event
```

**2. Schedule weekly post:**
```
[p]tc schedule #trade-info Monday 9 0 America/New_York
```

**3. Add information interactively:**
```
[p]tc addinfo
→ Select 3 options from dropdown menus
```

## 📦 Features

### 🔹 Interactive Dropdown Selection

Modern dropdown menus replace reaction-based selection for better UX.

**How It Works:**
- Post an addinfo message to create interactive interface
- Three dropdown menus: Option 1, Option 2, Option 3
- Select from all configured trade options
- Updates main message in real-time
- Shows completion notification when all 3 selected

**Example:**
```
[p]tc addinfo
→ Bot posts message with 3 dropdown menus
→ User selects "Silk Road" from Option 1
→ User selects "Tea Trade" from Option 2
→ User selects "Spice Markets" from Option 3
→ Trade Commission message updates with all selections
→ Completion notification posted (auto-deletes after 3 hours)
```

### 🔹 Unlimited Options

Configure as many trade options as needed globally.

**How It Works:**
- Options are stored globally (shared across all servers)
- Each option has emoji, title, and description
- Select any 3 for weekly Trade Commission
- Supports unicode and custom Discord emojis

**Managing Options:**
```
[p]tc setoption 🌊 "Maritime" Oceanic routes open
[p]tc removeoption "Maritime"
[p]tc listoptions
```

### 🔹 Weekly Scheduling

Automatically post Trade Commission messages on schedule.

**Configuration:**
```
[p]tc schedule #channel Monday 9 0 America/New_York
```

**Flow:**
1. Bot posts empty Trade Commission message at scheduled time
2. Pings configured role (if set)
3. Wait for admin to run `[p]tc addinfo`
4. Admin selects 3 options from dropdowns
5. Message updates with selected trade information

### 🔹 Emoji Group Titles

Organize options by emoji category with custom titles.

**How It Works:**
- Set custom titles for emoji groups in dropdown menus
- Helps organize large numbers of options
- Makes selection easier for users

**Configuration:**
```
[p]tc setgrouptitle 🔥 Fire Routes
[p]tc setgrouptitle 💎 Premium Trades
[p]tc listgrouptitles
[p]tc removegrouptitle 🔥
```

**Result:** Dropdown shows "Fire Routes" as group header for all 🔥 options.

### 🔹 Sunday Pre-Shop Notification

Scheduled notifications for Sunday shop restock events.

**Configuration:**
```
[p]tc sunday enable
[p]tc sunday time 20 0
[p]tc sunday message Shop restock in {hours} hours!
[p]tc sunday pingrole @Shoppers
[p]tc sunday eventhour 23
```

**How It Works:**
- Posts notification at configured time on Sundays
- Message shows hours until event (calculated from eventhour)
- Pings configured role
- Test with `[p]tc sunday test`

**Placeholders:**
- `{hours}` - Hours until event
- Automatically calculates based on current time and eventhour

### 🔹 Wednesday Sell Recommendation

Scheduled notifications for Wednesday sell events.

**Configuration:**
```
[p]tc wednesday enable
[p]tc wednesday time 10 0
[p]tc wednesday message Time to sell! Event in {hours} hours
[p]tc wednesday pingrole @Traders
[p]tc wednesday eventhour 14
```

**Same features as Sunday notifications, just for Wednesdays.**

### 🔹 Permission Management

Control who can use addinfo dropdowns.

**Roles:**
```
[p]tc addrole @TradeManager
[p]tc listroles
[p]tc removerole @TradeManager
```

**Individual Users:**
```
[p]tc adduser @Username
[p]tc listusers
[p]tc removeuser @Username
```

**Default:** Users with Manage Server permission always have access.

## 📝 Commands

**Base command:** `[p]tc` (alias for `[p]tradecommission`)

| Command | Description | Usage |
|---------|-------------|-------|
| `tradecommission` | Manage Trade Commission weekly messages. | `[p]tradecommission` |
| `schedule` | Schedule weekly Trade Commission messages. | `[p]tradecommission schedule <channel> <day> <hour> <minute> <timezone>` |
| `disable` | Disable weekly Trade Commission messages. | `[p]tradecommission disable` |
| `enable` | Enable weekly Trade Commission messages. | `[p]tradecommission enable` |
| `addrole` | Add a role that can use addinfo reactions. | `[p]tradecommission addrole <role>` |
| `removerole` | Remove a role from the addinfo allowed list. | `[p]tradecommission removerole <role>` |
| `listroles` | List all roles that can use addinfo reactions. | `[p]tradecommission listroles` |
| `adduser` | Add a user that can use addinfo reactions. | `[p]tradecommission adduser <user>` |
| `removeuser` | Remove a user from the addinfo allowed list. | `[p]tradecommission removeuser <user>` |
| `listusers` | List all users that can use addinfo reactions. | `[p]tradecommission listusers` |
| `settitle` | Set the title/header for Trade Commission messages. | `[p]tradecommission settitle <title>` |
| `setinitial` | Set the initial description shown before options are added. | `[p]tradecommission setinitial <description>` |
| `setpost` | Set the description shown after options are added. | `[p]tradecommission setpost <description>` |
| `setpingrole` | Set a role to ping when posting Trade Commission messages. | `[p]tradecommission setpingrole <role>` |
| `setnotification` | Set the notification message sent when all 3 options are selected. | `[p]tradecommission setnotification <message>` |
| `post` | Manually post a Trade Commission message now. | `[p]tradecommission post <channel>` |
| `addinfo` | Add information to the current week's Trade Commission message via buttons. | `[p]tradecommission addinfo` |
| `setoption` | Configure an option's information (Global Setting). | `[p]tradecommission setoption <emoji> <title> <description>` |
| `removeoption` | Remove an option by its title (Global Setting). | `[p]tradecommission removeoption <title>` |
| `listoptions` | List all configured trade options (Global Setting). | `[p]tradecommission listoptions` |
| `setimage` | Set the image to display in Trade Commission messages (Global Setting). | `[p]tradecommission setimage <image_url>` |
| `setgrouptitle` | Set a custom title for an emoji-grouped option category (Global Setting). | `[p]tradecommission setgrouptitle <emoji> <title>` |
| `removegrouptitle` | Remove a custom title for an emoji-grouped option category (Global Setting). | `[p]tradecommission removegrouptitle <emoji>` |
| `listgrouptitles` | List all custom emoji group titles (Global Setting). | `[p]tradecommission listgrouptitles` |
| `info` | Show current Trade Commission configuration. | `[p]tradecommission info <full>` |
| `testnow` | [Owner only] Test sending the weekly message immediately. | `[p]tradecommission testnow` |
| `sunday` | Configure Sunday pre-shop restock notifications. | `[p]tradecommission sunday` |
| `enable` | Enable Sunday pre-shop restock notifications. | `[p]tradecommission sunday enable` |
| `disable` | Disable Sunday pre-shop restock notifications. | `[p]tradecommission sunday disable` |
| `time` | Set the time for Sunday notifications. | `[p]tradecommission sunday time <hour> <minute>` |
| `message` | Set the message for Sunday notifications. | `[p]tradecommission sunday message <message>` |
| `pingrole` | Set a role to ping with Sunday notifications. | `[p]tradecommission sunday pingrole <role>` |
| `eventhour` | Set the hour when the Sunday event actually happens (for timestamp display). | `[p]tradecommission sunday eventhour <hour>` |
| `test` | Test the Sunday notification by sending it immediately. | `[p]tradecommission sunday test <use_configured>` |
| `wednesday` | Configure Wednesday sell recommendation notifications. | `[p]tradecommission wednesday` |
| `enable` | Enable Wednesday sell recommendation notifications. | `[p]tradecommission wednesday enable` |
| `disable` | Disable Wednesday sell recommendation notifications. | `[p]tradecommission wednesday disable` |
| `time` | Set the time for Wednesday notifications. | `[p]tradecommission wednesday time <hour> <minute>` |
| `message` | Set the message for Wednesday notifications. | `[p]tradecommission wednesday message <message>` |
| `pingrole` | Set a role to ping with Wednesday notifications. | `[p]tradecommission wednesday pingrole <role>` |
| `eventhour` | Set the hour when the Wednesday event actually happens (for timestamp display). | `[p]tradecommission wednesday eventhour <hour>` |
| `test` | Test the Wednesday notification by sending it immediately. | `[p]tradecommission wednesday test <use_configured>` |

## ⏰ Scheduled Notifications

### 🔹 Weekly Trade Commission

**Schedule:**
```
[p]tc schedule #trade-info Monday 9 0 America/New_York
```

**Flow:**
1. Every Monday at 9:00 AM, bot posts to #trade-info
2. Message shows initial description ("Coming soon...")
3. Pings configured role (if set)
4. Admin runs `[p]tc addinfo` to select options
5. Message updates with selected trade information

### 🔹 Sunday Shop Restock

**Schedule:**
```
[p]tc sunday enable
[p]tc sunday time 20 0
[p]tc sunday eventhour 23
[p]tc sunday message Pre-shop opens in {hours} hours! {ping_role}
[p]tc sunday pingrole @Shoppers
```

**Flow:**
1. Every Sunday at 20:00 (8 PM)
2. Bot posts notification to scheduled channel
3. Message shows hours until 23:00 (11 PM) event
4. Pings @Shoppers role

**Message Placeholders:**
- `{hours}` - Calculated hours until event
- `{ping_role}` - Mentions configured role

### 🔹 Wednesday Sell Event

**Schedule:**
```
[p]tc wednesday enable
[p]tc wednesday time 10 0
[p]tc wednesday eventhour 14
[p]tc wednesday message Time to sell! Event in {hours} hours
[p]tc wednesday pingrole @Traders
```

**Flow:**
1. Every Wednesday at 10:00 AM
2. Bot posts notification
3. Shows hours until 14:00 (2 PM) event
4. Pings @Traders role

## ⚙️ Configuration

### 🔹 Global Settings (Bot Owner)

**Options:**
- Shared across all servers using the cog
- Include emoji, title, and description
- Support unicode (🔥) and custom emojis (:custom:)

**Image:**
- Displayed when options are selected via addinfo
- Set by bot owner only
- Appears in embed when selections are made

**Group Titles:**
- Organize dropdown options by emoji category
- Example: All 🔥 emojis grouped under "Fire Routes"

### 🔹 Per-Server Settings

**Scheduling:**
- Channel, day, time, timezone for weekly post
- Sunday and Wednesday notification schedules
- Event hour for time calculations

**Messages:**
- Title: Main embed title
- Initial description: Shown before options selected
- Post description: Shown after options selected
- Ping role: Mentioned when posting
- Completion notification: Shown when all 3 options selected (auto-deletes after 3 hours)

**Permissions:**
- Roles: Allow specific roles to use addinfo
- Users: Allow specific individuals to use addinfo
- Default: Manage Server permission grants access

### 🔹 Message Placeholders

**Sunday/Wednesday Messages:**
- `{hours}` - Hours until event (calculated from eventhour)
- `{ping_role}` - Mentions the configured ping role

**Example:**
```
Message: "Pre-shop in {hours} hours! {ping_role}"
Result: "Pre-shop in 3 hours! @Shoppers"
```

## 🔐 Permissions Required

**Bot Permissions:**
- Send Messages
- Embed Links
- Manage Messages (for dropdowns)

**User Permissions:**
- Manage Server (default access)
- Or assigned via `addrole`/`adduser` commands
- Bot owner for global settings

## ⚠️ Important Notes

**Dropdown Interaction:**
- Modern UI replaces old reaction system
- Three separate dropdowns for 3 options
- All configured options available in each dropdown
- Real-time message updates

**Completion Notification:**
- Posted when all 3 options selected
- Automatically deleted after 3 hours
- Customizable with `setnotification`

**Time Calculations:**
- Sunday/Wednesday messages calculate hours until event
- Based on current time and configured eventhour
- Updates properly across timezone boundaries

**Custom Emojis:**
- Must be from server bot is in
- Bot needs access to use them
- Fallback to unicode if custom emoji unavailable

## 🔗 See Also

- [Home](Home)
- [GitHub Repository](https://github.com/adapdoaosdaoda/asdas-cogs)
