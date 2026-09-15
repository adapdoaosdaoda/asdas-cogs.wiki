# PersonalBork

Track and display days since owners last "borked" (made a mistake, crashed, etc.). This cog is a personal version of the BorkedSince cog, focusing on individual owner streaks rather than bot crashes.

## Commands

### bork
- **Usage:** `[p]bork <luo|melon> [reason]`
- **Restriction:** Bot Owner
- **Targets:**
  - `luo`: Mark Luo as "borked". Resets his personal streak.
  - `melon`: Mark the bot (Melon) as "borked". Invokes `[p]bs reset`.

### undo
- **Usage:** `[p]undo <luo|melon>`
- **Restriction:** Bot Owner
- **Targets:**
  - `luo`: Undo Luo's last bork and restore his streak.
  - `melon`: Undo the bot's last crash reset. Invokes `[p]bs undo`.

### borked
- **Usage:** `[p]borked [user_or_keyword]`
- **Restriction:** None
- Check how long it has been since a user last borked.
- **Special Keywords:**
  - `[p]borked luo`: Show's Luo's bork status (default if no argument provided).
  - `[p]borked melon`: Show the bot's crash history (invokes `[p]bs history` from BorkedSince).
- **Example response:** `Luo last borked 5 days ago.`

### pborkset stats
- **Usage:** `[p]pborkset stats [user]`
- **Restriction:** None
- Show detailed bork statistics, including current streak, longest streak, total borks, and recent history.

### pborkset setdate
- **Usage:** `[p]pborkset setdate <days_ago> [user]`
- **Restriction:** Bot Owner
- Manually set the last borked date for Luo or another user.

### pborkset clear
- **Usage:** `[p]pborkset clear <user>`
- **Restriction:** Bot Owner
- Clear all bork data for a specific user.

## Features

- **Personal Streaks:** Each owner has their own independent bork counter.
- **Bork History:** Records the date, streak lost, and reason for each bork.
- **Longest Streak:** Automatically tracks the all-time longest streak.
- **Undo Support:** If you bork by accident, you can immediately undo it via `[p]undo luo`.
- **Special Integration:** `!borked melon` and `!bork melon` allow easy access to the bot's overall crash history management.
