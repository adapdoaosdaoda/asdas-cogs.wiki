# Birthday

Automated birthday announcements with role assignment for Red-Discord bot. Forked from Vex-Cogs with enhanced privacy controls and customization options.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Configuration](#⚙️-configuration)
- [See Also](#🔗-see-also)
- [Credits](#📝-credits)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the Birthday cog
[p]cog install asdas-cogs birthday

# Load the cog
[p]load birthday

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Setup

The easiest way to configure Birthday is using the interactive wizard:

```
[p]bdset interactive
```

This will guide you through:
1. Setting the announcement channel
2. Creating/selecting the birthday role
3. Configuring announcement times
4. Customizing the birthday message

## 📦 Features

### 🔹 Automatic Role Assignment

On a user's birthday, they are automatically given a special "Birthday" role and it's removed the next day.

**How It Works:**
- At the configured role time (default: 00:00 UTC), users with birthdays today receive the role
- The next day, the role is automatically removed
- Separate timing control from announcement messages

### 🔹 Birthday Announcements

Send customizable celebration messages to a public channel.

**Customization Options:**
- Custom message text with placeholders `{name}` and `{mention}`
- Optional attached image (cake, balloons, etc.)
- Automatic emoji reactions on the announcement
- Separate timing control from role assignment

**Example Announcement:**

```
[p]bdset msgwithoutyear Happy Birthday {mention}! 🎉 Have an amazing day!
[p]bdset image [attach image]
[p]bdset reaction 🎂 🎈 🎁

→ Bot posts at configured time:
"Happy Birthday @Alice! 🎉 Have an amazing day!"
[attached birthday cake image]
[reactions: 🎂 🎈 🎁]
```

### 🔹 Privacy Controls

Restrict who can register birthdays and where they can do it.

**Required Roles:**
```
[p]bdset requiredrole @Member @Verified
```
Only users with these roles can use `[p]bday set`.

**Channel Restriction:**
```
[p]bdset setchannel #bot-commands
```
Users can only register birthdays in the specified channel.

### 🔹 Upcoming Birthdays

View birthdays happening soon with the upcoming command:

```
[p]bday upcoming
→ Lists birthdays in the next 7 days

[p]bday upcoming 30
→ Lists birthdays in the next 30 days
```

## 📝 Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `birthday` | Set and manage your birthday. | `[p]birthday` |
| `set` | Set your birthday. | `[p]birthday set <birthday>` |
| `remove` | Remove your birthday. This command works in DMs or in servers. | `[p]birthday remove` |
| `show` | Show your birthday. This command only works in DMs. | `[p]birthday show` |
| `upcoming` | View upcoming birthdays, defaults to 7 days. | `[p]birthday upcoming <days>` |
| `birthdaydebug` | Birthday debug commands. | `[p]birthdaydebug` |
| `bdset` | Birthday management commands for admins. | `[p]bdset` |
| `interactive` | Start interactive setup | `[p]bdset interactive` |
| `settings` | View your current settings | `[p]bdset settings` |
| `listall` | List all birthdays for members in a server. | `[p]bdset listall <guild_id>` |
| `time` | Set the time of day for both birthday messages and role updates. | `[p]bdset time <time>` |
| `roletime` | Set the time of day for birthday role updates. | `[p]bdset roletime <time>` |
| `messagetime` | Set the time of day for birthday message announcements. | `[p]bdset messagetime <time>` |
| `msgwithoutyear` | Set the message to send when the user did not provide a year. | `[p]bdset msgwithoutyear <message>` |
| `msgwithyear` | Set the message to send when the user did provide a year. | `[p]bdset msgwithyear <message>` |
| `channel` | Set the channel where the birthday message will be sent. | `[p]bdset channel <channel>` |
| `role` | Set the role that will be given to the user on their birthday. | `[p]bdset role <role>` |
| `forceset` | Force-set a specific user's birthday. | `[p]bdset forceset <user> <birthday>` |
| `forceremove` | Force-remove a user's birthday. | `[p]bdset forceremove <user>` |
| `zemigrate` | Import data from ZeCogs'/flare's fork of Birthdays cog | `[p]bdset zemigrate` |
| `rolemention` | Choose whether or not to allow role mentions in birthday messages. | `[p]bdset rolemention <value>` |
| `requiredrole` | Set up to 2 roles that users must have to set their birthday. | `[p]bdset requiredrole <role1> <role2>` |
| `requiredrolepurge` | Remove birthdays from the database for users who no longer have any required role. | `[p]bdset requiredrolepurge` |
| `setchannel` | Set a channel where users must use the birthday set command. | `[p]bdset setchannel <channel>` |
| `image` | Set an image to include in birthday announcements. | `[p]bdset image <image_url>` |
| `reaction` | Set emoji reactions to add to birthday announcement messages. | `[p]bdset reaction <emojis...>` |
| `test` | Send a test birthday announcement message. | `[p]bdset test <member>` |
| `forcesend` | Force send birthday announcements for anyone with a birthday today. | `[p]bdset forcesend` |
| `stop` | Stop the cog from sending birthday messages and giving roles in the server. | `[p]bdset stop` |
| `bdayinfo` | No description provided. | `[p]bdset bdayinfo` |

## ⚙️ Configuration

All configuration is done through the `[p]bdset` commands. The interactive wizard is recommended for initial setup.

### 🔹 Message Placeholders

Available placeholders for the announcement message:

| Placeholder | Description |
|-------------|-------------|
| `{name}` | User's display name |
| `{mention}` | Mentions the user (@User) |

**Example:**
```
[p]bdset msgwithoutyear 🎉 Happy Birthday {mention}! Wishing you an amazing day, {name}!
```

### 🔹 Timing

Birthday events occur at two separate times (UTC):

- **Role Time**: When the birthday role is assigned (default: 00:00 UTC)
- **Message Time**: When the announcement is sent (default: same as role time)

**Set both times at once:**
```
[p]bdset time 14:00
```

**Set times separately:**
```
[p]bdset roletime 00:00
[p]bdset messagetime 12:00
```

### 🔹 Configuration Storage

- **Per-Guild Settings**: Channel, role, message template, times, restrictions
- **Global User Data**: Birthdays are stored globally (user can have same birthday across servers)

## 🔗 See Also

- [Home](Home)
- [GitHub Repository](https://github.com/adapdoaosdaoda/asdas-cogs)

## 📝 Credits

Forked from [Vex-Cogs](https://github.com/Vexed01/Vex-Cogs).
