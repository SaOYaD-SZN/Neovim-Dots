<div align="center">

# Neovim-Dots

**A modular Neovim configuration written in Lua, with a plugin-driven development workflow.**

[![Neovim](https://img.shields.io/badge/Editor-Neovim-57A143?style=flat-square&logo=neovim&logoColor=white)](https://neovim.io/)
[![Language](https://img.shields.io/badge/Config-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)](https://www.lua.org/)
[![Plugin manager](https://img.shields.io/badge/Plugins-lazy.nvim-9b7bd5?style=flat-square)](https://github.com/folke/lazy.nvim)
[![License](https://img.shields.io/badge/License-MIT-667085?style=flat-square)](./LICENSE)

</div>

## Overview

Neovim-Dots is a personal Neovim setup organised around a small core configuration and separate plugin modules. It uses `lazy.nvim` to bootstrap and manage plugins, with the plugin specifications stored in `lua/plugins/`.

The configuration brings together editing, navigation, language tooling, Git integration, completion, debugging, testing, Markdown support, and visual customisation.

## Screenshots

<div align="center">

| Startup dashboard | Telescope |
| --- | --- |
| ![Neovim dashboard](./images/Dashboard.png) | ![Telescope picker](./images/Telescope.png) |

| File explorer and Markdown | Completion |
| --- | --- |
| ![Neo-tree and Markdown](./images/buffer-neotree-markdown.png) | ![Completion menu](./images/copilot-cmp.png) |

| Terminal testing | Colour picker |
| --- | --- |
| ![Testing terminal](./images/testing-terminal.png) | ![Colour picker](./images/cmp-colorPicker.png) |

</div>

## Features

- **Plugin management:** `lazy.nvim`, with a committed `lazy-lock.json` snapshot
- **Navigation:** Telescope, Neo-tree, Harpoon, Flash, and buffer management
- **Language tooling:** LSP configuration with Mason and automatic server setup
- **Completion:** `blink.cmp`, snippets, and completion integrations
- **Syntax and editing:** Treesitter, autopairs, autotagging, indentation guides, and text objects
- **Formatting and diagnostics:** none-ls sources for supported formatters and diagnostics
- **Development:** DAP debugging, Neotest, Git tools, database tooling, and live-server support
- **Writing and media:** Markdown tooling, image support, and clipboard image handling
- **Visuals:** theme configuration, status line, dashboard, and editor UI plugins
- **AI integrations:** plugin configurations for supported coding-assistant tools; external accounts/services may be required

Plugin availability and behaviour depend on each plugin's own requirements and the external tools installed on your system.

## Repository structure

```text
Neovim-Dots/
├── init.lua                 # Main entry point
├── lazy-lock.json           # Locked plugin revisions
├── lua/
│   ├── config/
│   │   ├── lazy.lua         # lazy.nvim bootstrap and setup
│   │   ├── options.lua      # Editor options
│   │   ├── keymaps.lua      # Key mappings
│   │   └── autocmds.lua     # Autocommands
│   ├── plugins/             # Plugin specifications
│   └── custom/              # Custom helpers
├── images/                  # README screenshots
├── spell/                   # Custom spell-file data
├── .luarc.json
├── .marksman.toml
└── README.md
```

## Requirements

- A recent Neovim release
- Git, for cloning the configuration and plugins
- Network access on first launch so `lazy.nvim` and the configured plugins can be downloaded

Many plugins also rely on external executables such as language servers, formatters, debuggers, search utilities, or language runtimes. Install only the tools that match the languages and features you plan to use. The exact requirements can vary by plugin and operating system.

## Installation

> **Back up your existing Neovim configuration first.** This repository is intended to become your `~/.config/nvim` directory.

### 1. Clone the repository

If you already have a Neovim configuration, move it aside first:

```bash
if [ -d "$HOME/.config/nvim" ]; then
  mv "$HOME/.config/nvim" "$HOME/.config/nvim.backup.$(date +%Y%m%d-%H%M%S)"
fi

git clone https://github.com/SaOYaD-SZN/Neovim-Dots.git "$HOME/.config/nvim"
```

### 2. Start Neovim

```bash
nvim
```

The configuration bootstraps `lazy.nvim` under Neovim's data directory and uses the plugin specifications in `lua/plugins/`. The first launch needs an internet connection to retrieve plugins.

### 3. Check the setup

Inside Neovim:

```vim
:Lazy
:checkhealth
```

Review any missing external tools reported by plugins you intend to use.

## Customization

### Editor options

Edit `lua/config/options.lua`.

### Key mappings

Edit `lua/config/keymaps.lua`. Keep mappings descriptive so they remain easy to discover.

### Autocommands

Edit `lua/config/autocmds.lua`.

### Plugin configuration

Add or modify a plugin specification in `lua/plugins/`. For example:

```lua
return {
  "author/plugin-name",
  opts = {},
  config = function(_, opts)
    -- Configure the plugin here.
  end,
}
```

After changing plugins, open Neovim and use `:Lazy` to inspect the plugin state. Commit updates to `lazy-lock.json` when the resolved plugin revisions change.

## Troubleshooting

- **Plugins did not install:** open `:Lazy`, check network access, and review the reported error.
- **A language server is missing:** install the server or runtime required for that language, then run `:Mason` where supported.
- **A formatter is unavailable:** install its executable and confirm it is on your `PATH`.
- **An option or mapping does not work:** inspect the corresponding file under `lua/config/` and check for errors with `:messages`.
- **A plugin breaks startup:** use `:Lazy` or temporarily disable the relevant specification in `lua/plugins/`.

## Credits

This setup depends on the work of the Neovim community and the maintainers of the plugins listed in `lazy-lock.json`. Their individual projects and licenses remain their own.

## License

See [LICENSE](./LICENSE).
