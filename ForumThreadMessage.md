# ForumThreadMessage

Automated message management for Discord forum threads with dynamic status updates and event integration. Works with EventChannels to provide real-time event status dashboards and role management.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Configuration](#⚙️-configuration)
- [Message Placeholders](#💲-message-placeholders)
- [See Also](#🔗-see-also)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the ForumThreadMessage cog
[p]cog install asdas-cogs forumthreadmessage

# Load the cog
[p]load forumthreadmessage

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Setup

Configure the forum channel to monitor and set welcome messages:

```
[p]forumthreadmessage channel #event-forum
[p]forumthreadmessage initialmessage Initializing thread for {thread_name}...
[p]forumthreadmessage editedmessage Setting up event...
[p]forumthreadmessage thirdedited default ✅ Thread is ready!
```

## 📦 Features

### 🔹 Automated Thread Welcome

Automatically posts messages when threads are created in monitored forum channels.

**How It Works:**
- Thread created → Bot posts initial message immediately
- After 2 seconds → Bot edits to second message
- After 4 seconds → Bot edits to third message (conditional)
- Optionally deletes the message after 6 seconds total

**Use Case:**
```
Thread created:
"Initializing thread..."

2s later:
"Checking requirements..."

4s later:
"✅ Thread is ready!"

6s later (if delete enabled):
[message deleted]
```

### 🔹 Event Integration

When threads are linked to Discord Scheduled Events (via EventChannels), messages become dynamic status dashboards.

**Displays:**
- Event name and role information
- Current sign-ups vs. required minimum
- Real-time status (ready/not ready)
- Interactive join/leave buttons

**Example Status Message:**
```
⚠️ Weekend Raid requires 5 sign-ups. Current: 3/5
[Join Event Role] button
```

### 🔹 Interactive Buttons

Add buttons for role management and admin controls.

**Role Button:**
Users can click to join/leave the event role directly from the thread.

```
[p]forumthreadmessage rolebutton enable
[p]forumthreadmessage rolebutton emoji 🎫
[p]forumthreadmessage rolebutton text Join Event
```

**Force Create Button:**
Allows admins to force channel creation even if minimums aren't met.

```
[p]forumthreadmessage forcecreate enable
[p]forumthreadmessage forcecreate addrole @EventOrganizer
```

### 🔹 Dynamic Event Updates

Automatically updates messages at key times before and during events.

**15-Minute Warning:**
```
[p]forumthreadmessage eventmessage enable15min
[p]forumthreadmessage eventmessage 15min_default ⏰ {event_name} starts in 15 minutes! Get ready!
```

**Event Start:**
```
[p]forumthreadmessage eventmessage enablestart
[p]forumthreadmessage eventmessage start_default 🚀 {event_name} is starting NOW! {role_mention}
```

### 🔹 Conditional Messaging

Show different messages based on whether event requirements are met.

**When Requirements Met:**
```
[p]forumthreadmessage thirdedited met ✅ {event_name} is ready! ({role_count}/{role_minimum})
```

**When Requirements Not Met:**
```
[p]forumthreadmessage thirdedited notmet ⚠️ {event_name} needs more sign-ups: {role_count}/{role_minimum}
```

## 📝 Commands

**Base command:** `[p]forumthreadmessage`

| Command | Description | Usage |
|---------|-------------|-------|
| `forumthreadmessage` | Configure automatic forum thread messages. | `[p]forumthreadmessage` |
| `channel` | Set the forum channel to monitor for new threads. | `[p]forumthreadmessage channel <channel>` |
| `initialmessage` | Set the initial message to send in new threads. | `[p]forumthreadmessage initialmessage <message>` |
| `editedmessage` | Set the message content after editing. | `[p]forumthreadmessage editedmessage <message>` |
| `thirdeditedmessage` | Set the message content for the third edit. | `[p]forumthreadmessage thirdeditedmessage <message>` |
| `thirdedited` | Configure conditional third edited message based on role minimum. | `[p]forumthreadmessage thirdedited` |
| `met` | Set the third edited message shown when role minimum IS met. | `[p]forumthreadmessage thirdedited met <message>` |
| `notmet` | Set the third edited message shown when role minimum is NOT met. | `[p]forumthreadmessage thirdedited notmet <message>` |
| `default` | Set the default third edited message. | `[p]forumthreadmessage thirdedited default <message>` |
| `delete` | Toggle whether to delete the message after editing. | `[p]forumthreadmessage delete <enabled>` |
| `rolebutton` | Configure role button settings. | `[p]forumthreadmessage rolebutton` |
| `enable` | Enable automatic role button creation on event threads. | `[p]forumthreadmessage rolebutton enable` |
| `disable` | Disable automatic role button creation on event threads. | `[p]forumthreadmessage rolebutton disable` |
| `emoji` | Set the emoji for the role button. | `[p]forumthreadmessage rolebutton emoji <emoji>` |
| `text` | Set the text label for the role button. | `[p]forumthreadmessage rolebutton text <text>` |
| `forcecreate` | Configure force create channels button settings. | `[p]forumthreadmessage forcecreate` |
| `enable` | Enable the force create channels button on event threads. | `[p]forumthreadmessage forcecreate enable` |
| `disable` | Disable the force create channels button on event threads. | `[p]forumthreadmessage forcecreate disable` |
| `addrole` | Add a role that can use the force create channels button. | `[p]forumthreadmessage forcecreate addrole <role>` |
| `removerole` | Remove a role from the force create channels permission list. | `[p]forumthreadmessage forcecreate removerole <role>` |
| `listroles` | List all roles that can use the force create channels button. | `[p]forumthreadmessage forcecreate listroles` |
| `eventmessage` | Configure conditional message updates based on event timing. | `[p]forumthreadmessage eventmessage` |
| `enable15min` | Enable message updates 15 minutes before event starts. | `[p]forumthreadmessage eventmessage enable15min` |
| `disable15min` | Disable message updates 15 minutes before event starts. | `[p]forumthreadmessage eventmessage disable15min` |
| `enablestart` | Enable message updates when event starts. | `[p]forumthreadmessage eventmessage enablestart` |
| `disablestart` | Disable message updates when event starts. | `[p]forumthreadmessage eventmessage disablestart` |
| `15min_met` | Set the message shown 15 min before start when role minimum IS met. | `[p]forumthreadmessage eventmessage 15min_met <message>` |
| `15min_notmet` | Set the message shown 15 min before start when role minimum is NOT met. | `[p]forumthreadmessage eventmessage 15min_notmet <message>` |
| `15min_default` | Set the default message shown 15 min before start. | `[p]forumthreadmessage eventmessage 15min_default <message>` |
| `15min_keywords` | Set title keywords for keyword-specific 15-min messages. | `[p]forumthreadmessage eventmessage 15min_keywords <keywords...>` |
| `15min_keyword_met` | Set keyword-specific message for 15 min before when role minimum IS met. | `[p]forumthreadmessage eventmessage 15min_keyword_met <message>` |
| `15min_keyword_notmet` | Set keyword-specific message for 15 min before when role minimum is NOT met. | `[p]forumthreadmessage eventmessage 15min_keyword_notmet <message>` |
| `15min_keyword_default` | Set keyword-specific default message for 15 min before. | `[p]forumthreadmessage eventmessage 15min_keyword_default <message>` |
| `start_met` | Set the message shown at event start when role minimum IS met. | `[p]forumthreadmessage eventmessage start_met <message>` |
| `start_notmet` | Set the message shown at event start when role minimum is NOT met. | `[p]forumthreadmessage eventmessage start_notmet <message>` |
| `start_default` | Set the default message shown at event start. | `[p]forumthreadmessage eventmessage start_default <message>` |
| `start_keywords` | Set title keywords for keyword-specific event-start messages. | `[p]forumthreadmessage eventmessage start_keywords <keywords...>` |
| `start_keyword_met` | Set keyword-specific message for event start when role minimum IS met. | `[p]forumthreadmessage eventmessage start_keyword_met <message>` |
| `start_keyword_notmet` | Set keyword-specific message for event start when role minimum is NOT met. | `[p]forumthreadmessage eventmessage start_keyword_notmet <message>` |
| `start_keyword_default` | Set keyword-specific default message for event start. | `[p]forumthreadmessage eventmessage start_keyword_default <message>` |
| `settings` | Show the current configuration for this server. | `[p]forumthreadmessage settings` |
| `debug` | Debug why the role button isn't appearing on a thread message. | `[p]forumthreadmessage debug <thread>` |
| `addbutton` | Manually add the role button to a thread's message. | `[p]forumthreadmessage addbutton <thread>` |
| `test` | Test the full message flow over 1 minute. | `[p]forumthreadmessage test <role>` |

## ⚙️ Configuration

### 🔹 Message Timing

The message editing sequence:
1. **Immediate**: Initial message posted when thread is created
2. **2 seconds**: First edit to "edited message"
3. **4 seconds**: Second edit to "third edited" message (conditional)
4. **6 seconds** (optional): Message deleted if delete is enabled

### 🔹 Event Requirements Integration

Requires **EventChannels** cog to be installed and configured for:
- Role minimum tracking (`{role_minimum}`)
- Event role counts (`{role_count}`)
- Conditional messaging (met/notmet variants)
- Interactive buttons

### 🔹 Keyword Filtering

Create custom messages for specific event types:

```
[p]forumthreadmessage eventmessage 15min_keywords raid pvp dungeon
[p]forumthreadmessage eventmessage 15min_keyword_raid ⚔️ Raid starting soon!
[p]forumthreadmessage eventmessage 15min_keyword_pvp 🏆 PvP match in 15 minutes!
```

If event name contains "raid", it uses the custom raid message instead of default.

## 💲 Message Placeholders

Available placeholders for all message templates:

| Placeholder | Description |
|-------------|-------------|
| `{thread_name}` | Title of the forum thread |
| `{event_name}` | Name of the linked scheduled event |
| `{role_count}` | Current number of members with event role |
| `{role_minimum}` | Required members (from EventChannels) |
| `{role_mention}` | Mentions the event role |

**Example:**
```
[p]forumthreadmessage thirdedited met ✅ {event_name} is ready! {role_count}/{role_minimum} signed up. {role_mention}
```

## 🔗 See Also

- [Home](Home)
- [EventChannels](EventChannels) - Required for advanced features
- [GitHub Repository](https://github.com/adapdoaosdaoda/asdas-cogs)
