# Dotfiles

This repository contains personal configuration files for **tmux** (`.tmux.conf`),
**Vim** (`.vimrc`), and setup guides for modern editor workflows including
**Neovim**.

---

## Configuration Overview

### 1. tmux (`.tmux.conf`)

* **Prefix:** Changed to `Ctrl-a` (`C-a`).
* **Reload Config:** `Prefix + r` reloads `~/.tmux.conf`.
* **Pane Navigation (Vim-style):**
  * `Ctrl-h` - Move left
  * `Ctrl-j` - Move down
  * `Ctrl-k` - Move up
  * `Ctrl-l` - Move right
* **Pane Splitting:**
  * `Prefix + \` - Split horizontally (side-by-side)
  * `Prefix + -` - Split vertically (top/bottom)
* **Pane Resizing:**
  * `Alt + h / j / k / l` - Resize pane in the corresponding direction by 5 cells.
* **Copy Mode & Clipboard:**
  * Vim keybindings enabled in copy mode (`mode-keys vi`).
  * `v` to begin selection, `y` / `Enter` to copy to macOS system clipboard (`pbcopy`).
  * Mouse drag and double/triple click selection copied to clipboard automatically.
* **UI & Status Bar:**
  * Top status bar showing session details, volume level, battery status, and timestamp.
  * 256-color terminal support (`screen-256color`).
  * Mouse support enabled (`mouse on`).

---

### 2. Vim (`.vimrc`)

* **Leader Key:** `,` (comma)
* **General Settings:**
  * Syntax highlighting enabled with `deus` color scheme.
  * Line numbers enabled with relative numbering (`set number relativenumber`).
  * System clipboard integration (`set clipboard=unnamed`).
  * 4-space indentation with `expandtab` and `smartindent`.
  * Visual line navigation (`j` -> `gj`, `k` -> `gk`).
  * Fast search highlighting (`<leader><space>` clears search highlights).
* **Key Mappings:**
  * `Ctrl + \` - Toggle NERDTree
  * `Ctrl + o` - Edit current directory
  * `Ctrl + t` - Open new tab
  * `<leader>q` - Format inner paragraph (`gqip`)
  * `<leader>l` - Toggle visible tabs and newlines (`listchars`)
* **Plugin Management:**
  * Managed via **Vundle**.
  * Featured plugins:
    * `NERDTree` - File explorer
    * `fzf.vim` / `CtrlP` / `Command-T` - Fuzzy finding
    * `vimagit` / `vim-gitgutter` - Git integration
    * `vim-airline` / `vim-airline-themes` / `vim-devicons` - Status line
      & file icons
    * Language plugins: `vim-ruby`, `vim-rails`, `vim-javascript`, `emmet-vim`
    * Utilities: `vim-autoformat`, `vim-multiple-cursors`, `vim-vinegar`,
      `vim-startify`

---

## Installation & Usage

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/dotfiles.git ~/.dotfiles
   cd ~/.dotfiles
   ```

2. **Symlink configuration files to your home directory:**

   ```bash
   ln -sf ~/.dotfiles/.tmux.conf ~/.tmux.conf
   ln -sf ~/.dotfiles/.vimrc ~/.vimrc
   ```

3. **Install Vim plugins using Vundle:**

   * Clone Vundle if not already installed:

     ```bash
     git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
     ```

   * Open Vim and install plugins:

     ```vim
     :PluginInstall
     ```

4. **Reload tmux configuration:**

   * Inside a tmux session, press `Ctrl-a` followed by `r`.

---

## ⚡ Kickass Neovim Setup Guide

Upgrade your terminal editing experience with **Neovim** (v0.9+), the modern,
Lua-first evolution of Vim.

### 1. Installation

Choose your package manager:

* **macOS (Homebrew):**

  ```bash
  brew install neovim ripgrep fd
  ```

* **Ubuntu / Debian:**

  ```bash
  sudo apt update
  sudo apt install neovim ripgrep fd-find git
  ```

* **Arch Linux:**

  ```bash
  sudo pacman -S neovim ripgrep fd git
  ```

---

### 2. Plugin Manager: `lazy.nvim`

`lazy.nvim` is the fastest, modern plugin manager for Neovim. Create your config
entry point at `~/.config/nvim/init.lua`:

```lua
-- ~/.config/nvim/init.lua

-- Leader Key
vim.g.mapleader = " "
vim.g.maplocalleader = " "

-- Options
vim.opt.number = true
vim.opt.relativenumber = true
vim.opt.shiftwidth = 2
vim.opt.tabstop = 2
vim.opt.expandtab = true
vim.opt.smartindent = true
vim.opt.clipboard = "unnamedplus"
vim.opt.termguicolors = true
vim.opt.signcolumn = "yes"
vim.opt.updatetime = 250

-- Bootstrap lazy.nvim
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.loop.fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none",
    "https://github.com/folke/lazy.nvim.git",
    "--branch=stable", lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

-- Load Plugins
require("lazy").setup("plugins")
```

---

### 3. Top Neovim Packages & Plugins

Create plugin specifications inside `~/.config/nvim/lua/plugins/` (e.g.
`~/.config/nvim/lua/plugins/init.lua`).

| Category | Plugin | Description |
| --- | --- | --- |
| **Theme** | `catppuccin/nvim` | Soothing pastel theme |
| **Syntax** | `nvim-treesitter/nvim-treesitter` | Fast AST parsing |
| **Fuzzy Finder** | `nvim-telescope/telescope.nvim` | File & grep finder |
| **LSP** | `neovim/nvim-lspconfig` | Native LSP configs |
| **Mason** | `williamboman/mason.nvim` | Package manager for LSPs |
| **Autocomplete** | `hrsh7th/nvim-cmp` | Autocompletion engine |
| **Git** | `lewis6991/gitsigns.nvim` | Git status in gutter |
| **File Tree** | `nvim-tree/nvim-tree.lua` | File explorer tree |
| **Statusline** | `nvim-lualine/lualine.nvim` | Sleek status line |
| **Which-Key** | `folke/which-key.nvim` | Keybindings guide popup |

#### Starter Plugin Configuration (`~/.config/nvim/lua/plugins/init.lua`)

```lua
return {
  -- Colorscheme
  {
    "catppuccin/nvim",
    name = "catppuccin",
    priority = 1000,
    config = function()
      vim.cmd.colorscheme("catppuccin-mocha")
    end,
  },

  -- Treesitter Syntax Parsing
  {
    "nvim-treesitter/nvim-treesitter",
    build = ":TSUpdate",
    config = function()
      require("nvim-treesitter.configs").setup({
        ensure_installed = {
          "lua",
          "vim",
          "bash",
          "javascript",
          "typescript",
          "python",
          "json",
        },
        highlight = { enable = true },
      })
    end,
  },

  -- Telescope Fuzzy Finder
  {
    "nvim-telescope/telescope.nvim",
    dependencies = { "nvim-lua/plenary.nvim" },
    keys = {
      { "<leader>ff", "<cmd>Telescope find_files<cr>", desc = "Find Files" },
      { "<leader>fg", "<cmd>Telescope live_grep<cr>", desc = "Live Grep" },
      { "<leader>fb", "<cmd>Telescope buffers<cr>", desc = "Buffers" },
    },
  },

  -- LSP & Mason Setup
  {
    "williamboman/mason.nvim",
    config = function()
      require("mason").setup()
    end,
  },
  {
    "neovim/nvim-lspconfig",
    dependencies = { "williamboman/mason.nvim" },
  },

  -- Status Line
  {
    "nvim-lualine/lualine.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      require("lualine").setup({ options = { theme = "catppuccin" } })
    end,
  },

  -- Git Gutter Signs
  {
    "lewis6991/gitsigns.nvim",
    config = function()
      require("gitsigns").setup()
    end,
  },

  -- Which-Key
  {
    "folke/which-key.nvim",
    event = "VeryLazy",
    config = function()
      require("which-key").setup()
    end,
  },
}
```
