# ActivityLogger

ActivityLogger is an advanced activity tracking system that logs message and voice channel activity with a focus on privacy and data aging.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)
- [Privacy and Data Aging](#🔐-privacy-and-data-aging)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the ActivityLogger cog
[p]cog install asdas-cogs activitylogger

# Load the cog
[p]load activitylogger

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

Check your own activity statistics:
```
[p]activity stats
```

## 📦 Features

- **Message and Voice Tracking:** Logs daily and hourly messages and voice channel minutes.
- **Streaks:** Calculates current and best daily activity streaks.
- **Leaderboards:** Ranks active members by messages or voice time.
- **Retention & Trends:** View server-wide trends, retention rates, and inactive members.
- **Historical Backtracking:** Can scan previous messages in channels to build historical activity data.
- **Interactive Dashboards:** Provides detailed, interactive views for server-wide and user-specific stats.

## 📝 Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `activity` | Activity logging commands. | `[p]activity` |
| `roles` | Add/Remove a role that can view other users' stats and interact with any buttons. | `[p]activity roles <role>` |
| `stats` | View activity stats with interactive period switching. | `[p]activity stats <member>` |
| `trends` | View global server trends. | `[p]activity trends <months>` |
| `leaderboard` | Paginated leaderboard for active members. | `[p]activity leaderboard <sort_by> <months>` |
| `inactive` | Find members inactive for X+ days. | `[p]activity inactive <days>` |
| `retention` | View server-wide retention. | `[p]activity retention` |
| `resetall` | DANGEROUS: Wipe all activity data. | `[p]activity resetall <confirm>` |
| `resetbacktrack` | Reset backtrack status. | `[p]activity resetbacktrack` |
| `dashboard` | Interactive dashboard. | `[p]activity dashboard` |
| `backtrack` | Sync history. | `[p]activity backtrack` |
| `commands` | List useful commands available to you, with a short explanation of each (tailored to your permission level). | `[p]commands` |

## 🔐 Privacy and Data Aging

ActivityLogger respects user privacy by not storing message content. It automatically purges data older than 1 year and removes data for users who left the server over 30 days ago.
