# BreakingArmy

Breaking Army is a comprehensive boss polling and run management system for the Breaking Army event in Where Winds Meet, featuring season rotations, voting, and live progress tracking.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Season Structure](#📅-season-structure)
- [Commands](#📝-commands)
  - [General](#🔹-general)
  - [Configuration](#🔹-configuration)
  - [Season Management](#🔹-season-management)
  - [Run Management](#🔹-run-management)
  - [Polling](#🔹-polling)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the BreakingArmy cog
[p]cog install asdas-cogs breakingarmy

# Load the cog
[p]load breakingarmy

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

First, configure your boss pool:
```
[p]ba config addboss "Dragon" 🐉
```

Then, start a poll to let users vote on the upcoming season's bosses:
```
[p]ba poll start
```

## 📦 Features

- **Boss Pool Management:** Keep a roster of available bosses with custom emotes.
- **Season Voting:** Hybrid ballot voting system for Anchors, Encore, and Guest bosses.
- **Season Rotation:** Automatically handles 6-week seasons, scheduling boss rotations weekly.
- **Live Run Tracking:** Start a run to display the current boss, tracking progress as bosses are defeated.
- **EventPolling Integration:** Automatically starts runs based on the winning times from the `EventPolling` cog schedule.

## 📅 Season Structure

Each season pairs bosses into weekly runs based on the Anchors, Encore, and Guest votes from the season poll. Most seasons run 4 weeks; some calendar months produce a "special" 5-week season with an extra Guest slot.

| Week | 4-Week Season | Week | 5-Week (Special) Season |
|------|----------------|------|---------------------------|
| 1 | Anchor 1 & Guest 1 | 1 | Anchor 1 & Guest 1 |
| 2 | Anchor 2 & Guest 2 | 2 | Anchor 2 & Guest 2 |
| 3 | Guest 3 & Guest 4 | 3 | Anchor 3 & Guest 3 |
| 4 | Anchor 2 & Anchor 1 (Encore) | 4 | Anchor 2 & Anchor 1 (Encore) |
| | | 5 | Guest 4 & Anchor 3 |

## 📝 Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `ba` | Breaking Army Management | `[p]ba` |
| `refresh` | Force update all active embeds (Poll and Season Live View). | `[p]ba refresh` |
| `clearall` | No description provided. | `[p]ba clearall` |
| `config` | No description provided. | `[p]ba config` |
| `adminrole` | No description provided. | `[p]ba config adminrole <role>` |
| `notifchannel` | Set the channel for Breaking Army start/advance notifications. Leave empty to disable. | `[p]ba config notifchannel <channel>` |
| `addboss` | No description provided. | `[p]ba config addboss <name> <emote>` |
| `newemote` | Set the emote used to indicate a New Priority boss. | `[p]ba config newemote <emote>` |
| `editboss` | Edit a boss's name and/or emote. | `[p]ba config editboss <old_name> <new_name> <new_emoji>` |
| `season` | No description provided. | `[p]ba season` |
| `setup` | No description provided. | `[p]ba season setup` |
| `setweek` | No description provided. | `[p]ba season setweek <week>` |
| `show` | No description provided. | `[p]ba season show` |
| `live` | No description provided. | `[p]ba season live` |
| `run` | No description provided. | `[p]ba run` |
| `start` | No description provided. | `[p]ba run start` |
| `next` | No description provided. | `[p]ba run next` |
| `cancel` | No description provided. | `[p]ba run cancel` |
| `poll` | No description provided. | `[p]ba poll` |
| `start` | No description provided. | `[p]ba poll start` |
| `snapshot` | No description provided. | `[p]ba poll snapshot` |
| `close` | No description provided. | `[p]ba poll close` |
| `resetvotes` | No description provided. | `[p]ba poll resetvotes` |
| `cleanup` | Remove votes from users who left or lost their member roles. | `[p]ba poll cleanup` |
