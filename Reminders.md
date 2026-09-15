# Reminders

Extended reminder system for Red-Discord bot with Discord's relative timestamp support, repeating reminders, and advanced scheduling. Based on AAA3A's Reminders cog.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Special Variables](#💲-special-variables)
- [Time Format Examples](#⏰-time-format-examples)
- [Configuration](#⚙️-configuration)
- [See Also](#🔗-see-also)
- [Credits](#📝-credits)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the Reminders cog
[p]cog install asdas-cogs reminders

# Load the cog
[p]load reminders

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

**Simple reminder:**
```
[p]remindme 30m Check the oven
```

**With Discord timestamp:**
```
[p]remindme 2h Meeting starts {time}
→ "Meeting starts in 2 hours" (updates dynamically)
```

**Repeating reminder:**
```
[p]remindme every day at 9am Daily standup {time}
```

**Remind in channel:**
```
[p]remind #general 1h Event begins {time}!
```

## 📦 Features

### 🔹 Discord Relative Timestamps

Use the `{time}` variable for dynamic timestamps that update in Discord.

**How It Works:**
- `{time}` is replaced with a Discord timestamp
- Shows relative time: "in 5 minutes", "in 2 hours", "tomorrow"
- Updates automatically in Discord client
- Respects user's timezone and locale

**Examples:**
```
[p]remindme 30m Meeting starts {time}
→ "Meeting starts in 30 minutes"

[p]remindme 1d Tomorrow's deadline is {time}
→ "Tomorrow's deadline is in 1 day"
```

### 🔹 Reminder Management

Full suite of commands to manage your reminders.

**List Reminders:**
```
[p]reminder list
→ Shows all your active reminders
```

**Edit Reminder:**
```
[p]reminder text <reminder_id> New reminder message
[p]reminder expires <reminder_id> 2h
[p]reminder repeat <reminder_id> every week
```

**Delete Reminders:**
```
[p]reminder remove <reminder_id>
[p]reminder clear
→ Remove all reminders
```

### 🔹 Repeating Reminders

Schedule reminders that repeat automatically.

**Syntax:**
```
[p]remindme every <interval> [at <time>] <message>
```

**Examples:**
```
[p]remindme every day at 9am Daily standup
[p]remindme every week Check weekly reports
[p]remindme every 3 hours Hydrate!
[p]remindme every monday at 10am Team meeting
```

### 🔹 Interactive Buttons

Reminders include interactive buttons for quick actions.

**Me Too Button:**
- Click to get the same reminder for yourself
- Useful for team reminders

**Snooze Button:**
- Postpone reminder by configured amount
- Quick way to delay without recreating

**Configuration:**
```
[p]setreminders me_too <true/false>
[p]setreminders snooze_view <true/false>
```

### 🔹 Command Scheduling

Schedule bot commands to run later.

**Syntax:**
```
[p]reminder fifo <time> <command>
```

**Examples:**
```
[p]reminder fifo 30m [p]announce Server maintenance complete
[p]reminder fifo 1h [p]role add @User @VIP
```

**Note:** Requires permission enabled by bot owner.

### 🔹 Scheduled Messages

Schedule the bot to send messages to specific channels.

**Syntax:**
```
[p]reminder say <channel> <time> <message>
```

**Examples:**
```
[p]reminder say #announcements 2h Event starting soon!
[p]reminder say #general tomorrow at 9am Good morning!
```

### 🔹 Timezone Support

Set your personal timezone for accurate scheduling.

**Set Timezone:**
```
[p]reminder timezone America/New_York
[p]reminder timezone Europe/London
[p]reminder timezone Asia/Tokyo
```

**View Current:**
```
[p]reminder timezone
→ Shows your current timezone setting
```

### 🔹 Context Menu Integration

Right-click on any message to create a reminder.

**How to Use:**
1. Right-click message
2. Select "Apps" → "Remind Me this Message"
3. Enter time in modal dialog
4. Get reminded with link to original message

### 🔹 Auto-Delete

Automatically delete reminder messages after a set time.

**Per Reminder:**
```
[p]reminder auto_delete <reminder_id> 5m
→ Deletes reminder message 5 minutes after sending
```

**Global Default:**
```
[p]setreminders auto_delete_minutes 10
→ All reminders auto-delete after 10 minutes
```

## 📝 Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `remindme` | Create a reminder with optional reminder text or message. | `[p]remindme <time> <message_or_text>` |
| `remind` | Create a reminder with optional reminder text or message, in a channel with an user/role ping. | `[p]remind <destination> <targets> <time> <message_or_text>` |
| `reminder` | List, edit and delete existing reminders, or create FIFO/commands or Say reminders. | `[p]reminder` |
| `fifo` | Create a FIFO/command reminder. The chosen command will be executed with you as invoker. Don't provide the prefix. | `[p]reminder fifo <destination> <time> <command>` |
| `say` | Create a reminder who will say/send text. | `[p]reminder say <destination> <time> <text>` |
| `timetips` | Show time parsing tips. | `[p]reminder timetips` |
| `timezone` | Set your timezone for the time converter. | `[p]reminder timezone <timezone>` |
| `list` | List your existing reminders. | `[p]reminder list <card> <content_type> <sort>` |
| `remove` | Remove existing Reminder(s) from their IDs. | `[p]reminder remove <reminders>` |
| `edit` | Edit an existing Reminder from its ID. | `[p]reminder edit <reminder>` |
| `text` | Edit the text of an existing Reminder from its ID. | `[p]reminder text <reminder> <text>` |
| `expires` | Edit the expires time of an existing Reminder from its ID. | `[p]reminder expires <reminder> <time>` |
| `repeat` | Edit the repeat of an existing Reminder from its ID. | `[p]reminder repeat <reminder> <repeat>` |
| `auto_delete` | Edit the auto-delete time of an existing Reminder from its ID. | `[p]reminder auto_delete <reminder> <minutes>` |
| `clear` | Clear all your existing reminders. | `[p]reminder clear <confirmation>` |
| `timestamps` | Get a list of Discord timestamps for a given time. You can provide a repeat. | `[p]reminder timestamps <repeat_times> <time>` |
| `setreminders` | Configure Reminders. | `[p]setreminders` |
| `clearuserreminders` | Clear all existing reminders for a user. | `[p]setreminders clearuserreminders <user> <confirmation>` |
| `getdebugloopstatus` | Get an embed to check loop status. | `[p]setreminders getdebugloopstatus` |
| `migratefromremindme` | Migrate Reminders from RemindMe by PhasecoreX. | `[p]setreminders migratefromremindme` |
| `migratefromfifo` | Migrate Reminders from FIFO by Fox. | `[p]setreminders migratefromfifo` |

## 💲 Special Variables

### 🔹 Time Variable

**`{time}`** - Discord relative timestamp

**How It Works:**
- Automatically replaced with Discord timestamp format
- Shows time relative to viewer ("in X minutes", "tomorrow at X")
- Updates dynamically based on current time
- Respects viewer's timezone and locale

**Examples:**
```
Event starts {time}
→ "Event starts in 2 hours"

Meeting {time}
→ "Meeting tomorrow at 3:00 PM"

Deadline is {time}
→ "Deadline is in 3 days"
```

## ⏰ Time Format Examples

The cog supports flexible time parsing. Use `[p]reminder timetips` for the full guide.

### 🔹 Relative Times

```
30s        → 30 seconds
5m         → 5 minutes
2h         → 2 hours
1d         → 1 day
3w         → 3 weeks
```

### 🔹 Absolute Times

```
tomorrow at 3pm
next friday at 5:30pm
2024-12-25 at 9am
january 15 at noon
```

### 🔹 Repeating Intervals

```
every day
every week
every monday
every 3 hours
every day at 9am
every friday at 5pm
```

### 🔹 Cron Expressions

```
0 9 * * *          → Daily at 9am
0 */2 * * *        → Every 2 hours
0 9 * * 1          → Every Monday at 9am
0 0 1 * *          → First day of each month
```

### 🔹 Complex Examples

```
[p]remindme 2h30m Complex timing
[p]remindme tomorrow at 3:30pm Appointment
[p]remindme every weekday at 9am Daily standup
[p]remindme in 3 days Review proposal
```

## ⚙️ Configuration

### 🔹 User Settings

**Timezone:**
Set your timezone for accurate scheduling:
```
[p]reminder timezone America/Los_Angeles
```

Find your timezone: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

### 🔹 Bot Owner Settings

**Limits:**
```
[p]setreminders maximum_user_reminders 20
→ Default: 20 reminders per user
```

**Features:**
```
[p]setreminders me_too true
[p]setreminders snooze_view true
[p]setreminders fifo_allowed true
[p]setreminders repeat_allowed true
```

**Auto-Delete:**
```
[p]setreminders auto_delete_minutes 10
→ Reminders auto-delete after 10 minutes
→ Set to 0 to disable
```

## 🔐 Permissions Required

**Bot Permissions:**
- Send Messages
- Embed Links
- Add Reactions (for buttons)
- Read Message History (for context menu)

**User Permissions:**
- Regular users can create reminders for themselves
- Manage Guild or Administrator needed for `[p]remind` to channels
- Bot Owner only for `[p]setreminders` configuration

## ⚠️ Important Notes

**Command Scheduling (`fifo`):**
- Disabled by default for security
- Bot owner must enable with `[p]setreminders fifo_allowed true`
- Commands run with bot owner permissions
- Use carefully to avoid abuse

**Repeating Reminders:**
- Can be disabled by bot owner
- Use reasonable intervals to avoid spam
- Edit or remove if no longer needed

**Timezone Accuracy:**
- Always set your timezone for accurate scheduling
- Absolute times (e.g., "tomorrow at 3pm") use your timezone
- Relative times (e.g., "2h") are timezone-independent

**Auto-Delete:**
- Per-reminder setting overrides global default
- Set to 0 to disable for specific reminder
- Useful for keeping channels clean

## 🔗 See Also

- [Home](Home)
- [AAA3A's Reminders Cog](https://github.com/AAA3A-AAA3A/AAA3A-cogs)
- [Discord Timestamp Format](https://discord.com/developers/docs/reference#message-formatting-timestamp-styles)

## 📝 Credits

Based on AAA3A's Reminders cog with added support for Discord relative timestamps using the `{time}` variable.
