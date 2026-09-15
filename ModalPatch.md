# ModalPatch

ModalPatch is a runtime utility cog that monkey-patches `discord.py` to enable Discord API v10 Rich Modal features, such as Selects and TextDisplays, seamlessly.

## 📚 Table of Contents

- [Quick Start](#🚀-quick-start)
- [Features](#📦-features)
- [Commands](#📝-commands)

## 🚀 Quick Start

### 🔸 Installation

```bash
# Add the repository to your Red-Discord bot
[p]repo add asdas-cogs https://github.com/adapdoaosdaoda/asdas-cogs

# Install the ModalPatch cog
[p]cog install asdas-cogs modalpatch

# Load the cog
[p]load modalpatch

# Verify it loaded successfully
[p]cogs
```

### 🔸 Basic Usage

Once loaded, this cog works automatically in the background to patch `discord.py`. You can test if it's working using the provided command:
```
[p]modal_test
```

## 📦 Features

- **Rich Modal Support:** Enables `StringSelect`, `RoleSelect`, `ChannelSelect`, `UserSelect`, and `MentionableSelect` components within `discord.ui.Modal`.
- **TextDisplays:** Supports `TextDisplay` components inside Modals.
- **Auto-Boxing:** Automatically wraps Selects inside `Label` components to comply with the Discord API schema.
- **Background Operation:** Applies and removes the monkey patches dynamically upon load and unload.

## 📝 Commands

### 🔹 Owner Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `modal_test` | Launches the modal via a button bridge. | `[p]modal_test` |
