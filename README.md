# Dotfiles

This repository contains personal configuration files for **tmux** (`.tmux.conf`)
and **Vim** (`.vimrc`).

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
