# Voters

Voters is a utility cog that displays lists of users who have participated in polls created by the `EventPolling` and `BreakingArmy` cogs.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the Voters cog
[p]cog install asdas-cogs voters

# Load the cog
[p]load voters

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

View the list of members who have participated in active polls:
```
[p]voters
```

## 📦 Features

- **Aggregated Voter Lists:** Combines and displays voting participation from both Breaking Army and Event Polls.
- **Role-Based Access Control:** Configure specific roles that are allowed to view the voter lists.
- **Dependency Checking:** Runs daily health checks to ensure the required cogs (`EventPolling` and `BreakingArmy`) are loaded, alerting bot owners if they are missing.

## 📝 Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `voters` | Show list of voters or manage settings. | `[p]voters` |
| `settings` | Manage Voters configuration. | `[p]voters settings` |
| `addrole` | Add a role to the allowed list for the !voters command. | `[p]voters settings addrole <role>` |
| `removerole` | Remove a role from the allowed list. | `[p]voters settings removerole <role>` |
| `listroles` | List all allowed roles. | `[p]voters settings listroles` |
