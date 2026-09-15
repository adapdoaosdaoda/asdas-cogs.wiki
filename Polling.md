# Polling

Interactive event scheduling polls with conflict detection and visual calendar generation. Designed for guild event coordination with weighted voting and automatic conflict resolution.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Event Types](#⚙️-event-types)
- [Voting System](#💲-voting-system)
- [See Also](#🔗-see-also)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the Polling cog
[p]cog install asdas-cogs polling

# Load the cog
[p]load polling

# Install required dependencies
pip install Pillow
pip install git+https://github.com/jay3332/pilmoji

# Verify it loaded successfully
[p]cogs
```

**Important:** Pillow is required for calendar generation. Pilmoji is highly recommended for emoji rendering in calendars.

### 🔸 Basic Usage

Create a poll for weekly event scheduling:

```
[p]eventpoll create Week 42 Schedule
→ Bot posts interactive poll with event buttons

Users click buttons to vote for event times

[p]eventpoll calendar 123456789
→ Bot posts visual calendar that updates with votes

[p]eventpoll results 123456789
→ View current voting results
```

## 📦 Features

### 🔹 Interactive Voting

Button and dropdown-based interface for scheduling events.

**How It Works:**
- Poll message displays colored buttons for each event type
- Users click event button → Select slot → Choose day → Pick time
- Votes are recorded and poll updates in real-time
- Users can vote for multiple events at different times

**Example Flow:**
```
User clicks [⚡ Breaking Army] button
→ Dropdown: "Select Slot" (Slot 1 or Slot 2)
→ Dropdown: "Select Day" (Monday-Sunday)
→ Dropdown: "Select Time" (Available times)
→ Vote recorded!
```

### 🔹 Conflict Detection

Prevents users from voting for overlapping events.

**How It Works:**
- Each event has a defined duration
- When user votes, bot checks for time conflicts
- Blocks votes that would overlap with existing votes
- Considers event durations in conflict checking

**Example:**
```
User votes: Breaking Army (60 min duration) at 20:00
User tries: Party (10 min) at 20:30
→ ❌ Blocked: Overlaps with Breaking Army (20:00-21:00)

User tries: Party at 21:15
→ ✅ Allowed: No overlap
```

### 🔹 Weighted Voting

Votes contribute points based on time proximity to calculate winning times.

**Point System:**
- **5 points**: Exact time match
- **2 points**: ±30 minutes from voted time
- **1 point**: ±1 hour from voted time

**Example:**
```
3 users vote for event at 20:00
2 users vote for event at 20:30
1 user votes for event at 21:00

Winning time calculation:
- 20:00: 15 pts (3×5)
- 20:30: 13 pts (2×5 + 3×1)
- 21:00: 9 pts (1×5 + 2×2)
→ Winner: 20:00
```

### 🔹 Event Prioritization

Automatic conflict resolution when multiple events want the same time.

**Priority Order (Highest to Lowest):**
1. Hero's Realm 🛡️
2. Sword Trial ⚔️
3. Party 🎉
4. Breaking Army ⚡
5. Showdown 🏆

If two events have winning times that conflict, the higher priority event gets the slot.

### 🔹 Visual Calendar

Generates PNG calendar images showing the weekly schedule.

**Two Calendar Modes:**

**Live Calendar:**
```
[p]eventpoll calendar <message_id>
```
- Updates immediately with every vote
- Real-time visual feedback
- Good for active voting periods

**Weekly Calendar:**
```
[p]eventpoll weeklycalendar <message_id>
```
- Updates only on Mondays at 10 AM
- Stable weekly reference
- Good for finalized schedules

**Calendar Features:**
- 7-day grid (Monday-Sunday)
- Time slots from 18:00-24:00
- Color-coded event blocks
- Emoji indicators (with pilmoji)
- Fallback text labels (without pilmoji)

### 🔹 Auto-Updating Results

Separate results embed that updates automatically.

```
[p]eventpoll postresults <message_id>
```

Displays:
- Winning times for each event
- Vote counts per time slot
- Current participation stats
- Updates as votes come in

### 🔹 Data Backup & Recovery

Automatic daily backups and manual export/import tools.

**Auto-Backup:**
- Saves poll data daily
- Stores in cog data directory
- Preserves vote history

**Manual Export:**
```
[p]eventpoll export
→ Creates backup file of latest active poll
```

**Manual Import:**
```
[p]eventpoll import backup.json <poll_id>
→ Restores votes from backup

[p]eventpoll import backup.json <poll_id> true
→ Merges votes with existing data
```

## 📝 Commands

**Base command:** `[p]eventpoll`

**Required Permission:** Manage Server (for management commands)

| Command | Description | Usage |
|---------|-------------|-------|
| `eventpoll` | Event polling commands | `[p]eventpoll` |
| `create` | Create a new event scheduling poll | `[p]eventpoll create <title>` |
| `overwrite` | Overwrite an existing bot message with a new event poll | `[p]eventpoll overwrite <message_id> <title>` |
| `updateembed` | Update an existing poll embed without altering poll results | `[p]eventpoll updateembed <message_id>` |
| `updateall` | Force update all active poll embeds across all guilds | `[p]eventpoll updateall` |
| `results` | Show the results of a poll | `[p]eventpoll results <message_id>` |
| `end` | End a poll and remove it from the database | `[p]eventpoll end <message_id>` |
| `clear` | Clear a user's votes from a poll | `[p]eventpoll clear <message_id> <user>` |
| `cleanup` | Remove votes from users who left or lost their member roles in all active polls. | `[p]eventpoll cleanup` |
| `refresh` | Manually update all related messages (poll, calendars, results) for a specific poll | `[p]eventpoll refresh <message_id>` |
| `calendar` | Post an auto-updating calendar view for a poll | `[p]eventpoll calendar <message_id>` |
| `weeklycalendar` | Post a weekly calendar view for a poll (updates only on Monday at 10 AM) | `[p]eventpoll weeklycalendar <message_id>` |
| `postresults` | Post an auto-updating results embed for a poll (updates every Monday at 10 AM) | `[p]eventpoll postresults <message_id>` |
| `overwritecalendar` | Overwrite an existing bot message with a calendar embed | `[p]eventpoll overwritecalendar <message_id_to_overwrite> <poll_message_id>` |
| `overwriteweeklycalendar` | Overwrite an existing bot message with a weekly calendar embed | `[p]eventpoll overwriteweeklycalendar <message_id_to_overwrite> <poll_message_id>` |
| `updateweeklysnapshot` | Manually update the weekly calendar snapshot with current poll results | `[p]eventpoll updateweeklysnapshot <message_id>` |
| `overwriteresults` | Overwrite an existing bot message with a results embed | `[p]eventpoll overwriteresults <message_id_to_overwrite> <poll_message_id>` |
| `setchannel` | Set the channel for event notifications. Leave empty to disable. | `[p]eventpoll setchannel <channel>` |
| `setlogchannel` | Set the channel that receives owner-status log messages (schedule change summaries). Leave empty to disable. | `[p]eventpoll setlogchannel <channel>` |
| `setmessage` | Set the notification message. | `[p]eventpoll setmessage <option> <message>` |
| `setrole` | Set a role to be mentioned for a specific event. | `[p]eventpoll setrole <event_name> <role>` |
| `settings` | View current eventpoll configuration settings. | `[p]eventpoll settings` |
| `testnotif` | Test an event notification message in the current channel. | `[p]eventpoll testnotif <event_name>` |
| `export` | Manually create a backup of the latest active poll | `[p]eventpoll export` |
| `import` | Import votes from a backup file into an existing poll | `[p]eventpoll import <backup_filename> <target_poll_id> <merge> <source_poll_id>` |
| `test` | Test the export/import functionality | `[p]eventpoll test` |
| `listbackups` | List all available backup files | `[p]eventpoll listbackups` |
| `exportpath` | Set the path to export the schedule JSON file for the website. | `[p]eventpoll exportpath <path>` |
| `exportguild` | Set the guild ID to export for the website. Leave empty to export all guilds. | `[p]eventpoll exportguild <guild_id>` |
| `forceexport` | Force an immediate export of the schedule JSON. | `[p]eventpoll forceexport` |
| `schedule` | Privately view (and vote on) the event schedule poll (ephemeral). | `[p]schedule` |
| `schedule show` | Privately view the active event schedule calendar, optionally in another timezone. | `[p]schedule show [timezone]` |

## ⚙️ Event Types

The polling system supports 5 pre-configured event types for guild coordination:

### 🔹 Hero's Realm 🛡️

**Color:** Grey
**Duration:** 60 minutes
**Frequency:** Fixed-Days (Wed, Fri, Sat, Sun)
**Priority:** Highest

Users vote for time only; event automatically scheduled for all applicable days.

### 🔹 Sword Trial ⚔️

**Color:** Grey
**Duration:** 60 minutes
**Frequency:** Fixed-Days (Wed, Fri, Sat, Sun)
**Priority:** High

Same behavior as Hero's Realm but lower priority for conflict resolution.

### 🔹 Party 🎉

**Color:** Green
**Duration:** 10 minutes
**Frequency:** Daily
**Priority:** Medium

Short-duration daily event. Users select specific day and time.

### 🔹 Breaking Army ⚡

**Color:** Blue
**Duration:** 60 minutes
**Frequency:** Weekly (2 slots)
**Priority:** Low

Two independent weekly slots. Users choose slot number, day, and time.

### 🔹 Showdown 🏆

**Color:** Red
**Duration:** 60 minutes
**Frequency:** Weekly (2 slots)
**Priority:** Lowest

Two independent weekly slots. Users choose slot number, day, and time.

### 🔹 Guild Wars 🏰 (Blocked Time)

**Not an event type, but a blocked time period:**
- **When:** Saturday & Sunday, 20:30-22:00
- **Effect:** Users cannot vote for any events during this window
- **Purpose:** Reserves time for guild-wide activity

## 💲 Voting System

### 🔹 How Voting Works

1. **Select Event:** Click colored button for event type
2. **Choose Slot:** (For multi-slot events) Select slot 1 or 2
3. **Pick Day:** Select day of week
4. **Select Time:** Choose from available times
5. **Confirmation:** Vote recorded and poll updates

### 🔹 Conflict Rules

**Duration-Based:**
- Events have defined durations (10 or 60 minutes)
- New votes cannot overlap with existing votes
- Considers both event start and end times

**Example Conflicts:**
```
✅ Breaking Army 20:00 + Party 21:30 = Allowed
❌ Breaking Army 20:00 + Party 20:30 = Blocked (overlap)
❌ Party 20:00 + Breaking Army 19:30 = Blocked (overlap)
```

**Event-Specific Blocks:**
- Cannot vote during Guild Wars time (Sat/Sun 20:30-22:00)
- Custom blocks for specific event combinations
- Fixed-day events auto-apply to all applicable days

### 🔹 Result Calculation

**Winning Time:**
- Sum weighted points for each time slot
- Highest total wins
- Ties resolved by earliest time

**Conflict Resolution:**
- If winning times overlap, use event priority
- Higher priority event gets the slot
- Lower priority event gets next-best time

**Example:**
```
Party wins at 20:00 (50 points)
Breaking Army wins at 20:00 (45 points)

→ Party has higher priority
→ Party scheduled at 20:00
→ Breaking Army gets next-best slot (e.g., 19:00)
```

## 🔐 Permissions Required

**Bot Permissions:**
- Send Messages
- Embed Links
- Attach Files (for calendar images)
- Add Reactions (for button interactions)

**User Permissions:**
- Manage Server (for poll management commands)
- Regular users can vote without special permissions

## ⚠️ Important Notes

**Dependencies:**
- **Pillow**: Required for calendar generation (will fail without it)
- **pilmoji**: Highly recommended for emoji rendering
  - Without: Calendars use text labels ("HR", "ST", "PY", etc.)
  - With: Calendars show emoji icons (🛡️, ⚔️, 🎉, etc.)

**Calendar Updates:**
- Live calendars update immediately (may cause rate limiting with many voters)
- Weekly calendars update once per week (stable, no rate limit issues)

**Blocked Times:**
- Guild Wars blocking is hardcoded (Sat/Sun 20:30-22:00)
- Modify `polling.py` to change blocked times
- Custom event blocks defined in source code

**Event Configuration:**
- Event types, colors, durations are hardcoded
- Timezone display defaults to "UTC+1"
- Modify `polling.py` to customize events

## 🔗 See Also

- [Home](Home)
- [GitHub Repository](https://github.com/adapdoaosdaoda/asdas-cogs)
