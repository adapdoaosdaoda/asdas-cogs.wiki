# GuildOps

GuildOps synchronizes guild membership using Discord Embeds and OCR. It updates a configured Google Sheet by scanning application forms and reading attached OCR screenshot updates.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Requirements](#⚠️-requirements)
- [Commands](#📝-commands)
  - [Configuration](#🔹-configuration)
  - [Operations](#🔹-operations)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the GuildOps cog
[p]cog install asdas-cogs guildops

# Load the cog
[p]load guildops

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

Check your GuildOps configuration status:
```
[p]guildops status
```

## 📦 Features

- **Google Sheets Sync:** Automatically updates a Google Sheet with member information and statuses.
- **Application Forms:** Scans a forms channel for embed applications and adds them to the sheet.
- **OCR Sync:** Scans screenshots uploaded to an OCR channel and uses Tesseract to determine user status (e.g., Active, Left).
- **Auto-Sorting:** Automatically sorts the Google Sheet on a configurable interval.
- **Role Auditing:** Checks for users with the Member role who are missing from the spreadsheet.

## ⚠️ Requirements

- **Tesseract OCR:** Required for image processing.
  - Ubuntu/Debian: `sudo apt-get install tesseract-ocr`
  - MacOS: `brew install tesseract`
  - Windows: Download from the official wiki.
- **Google Service Account:** A `service_account.json` file must be placed in the cog's data folder. Use `[p]opset creds` for instructions.

## 📝 Commands

All commands require Manage Guild permission.

| Command | Description | Usage |
|---------|-------------|-------|
| `opset` | Configuration for GuildOps. | `[p]opset` |
| `sheet` | Set the Google Sheet ID. | `[p]opset sheet <sheet_id>` |
| `forms` | Set the channel to scan for application forms. | `[p]opset forms <channel>` |
| `ocr` | Set the channel to listen for screenshots. | `[p]opset ocr <channel>` |
| `roles` | Set the Member and Left/Guest roles for automated role updates. | `[p]opset roles <member_role> <left_role>` |
| `debugocr` | Toggle showing raw OCR text for debugging. | `[p]opset debugocr <toggle>` |
| `ocrthreshold` | Set the brightness threshold for OCR (0-255). High = target bright white text only. | `[p]opset ocrthreshold <value>` |
| `ocrfilter` | Toggle the underline-removal filter. | `[p]opset ocrfilter <toggle>` |
| `ocrconnectivity` | Toggle the connectivity filter (keeps gray pixels only if attached to white). | `[p]opset ocrconnectivity <toggle>` |
| `sortinterval` | Set the auto-sort interval in minutes (0 to disable). | `[p]opset sortinterval <minutes>` |
| `creds` | Instructions for setting up Google Sheets credentials. | `[p]opset creds` |
| `status` | Check GuildOps status and configuration. | `[p]opset status` |
| `guildops` | GuildOps main commands. | `[p]guildops` |
| `status` | Show GuildOps status (Alias for opset status). | `[p]guildops status` |
| `processform` | Manually process a form message by ID. | `[p]guildops processform <message_id>` |
| `processocr` | Manually process an OCR screenshot by message ID. | `[p]guildops processocr <message_id>` |
| `debugimage` | Process an OCR image and upload the resulting 'binary' version. | `[p]guildops debugimage <message_id>` |
| `synchistory` | Sync history from Forms or OCR channel. | `[p]guildops synchistory <channel_type> <limit>` |
| `sort` | Manually sort the Google Sheet (Active top, A-Z by IGN). | `[p]guildops sort` |
| `setleft` | Manually set a member's status to 'Left' by IGN. | `[p]guildops setleft <ign>` |
| `checkmembers` | Check for users with the member role who are not in the sheet. | `[p]guildops checkmembers` |
| `cmdaccess` | Bot owner only. DM-friendly audit of every loaded command: DM-usability and role-tier access per mutual guild. | `[p]cmdaccess` |
