# Dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## Quick Start

```bash
# Install chezmoi and apply dotfiles in one command
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply $GITHUB_USERNAME

# Or if chezmoi is already installed
chezmoi init $GITHUB_USERNAME
chezmoi apply
```

## Prerequisites

### macOS

Install [Homebrew](https://brew.sh/), then install core dependencies:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install chezmoi git
```

### Arch Linux

```bash
sudo pacman -S chezmoi git base-devel
```

## Installation

### 1. Initialize chezmoi

```bash
# Clone and initialize (replace with your GitHub username)
chezmoi init git@github.com:$GITHUB_USERNAME/dotfiles.git

# Preview changes before applying
chezmoi diff

# Apply the dotfiles
chezmoi apply
```

### 2. Install Dependencies

#### macOS

```bash
# Install all Homebrew packages from Brewfile
brew bundle install --file=$(chezmoi source-path)/Brewfile

# Install zplug plugins (will prompt on first shell launch)
zplug install
```

#### Arch Linux

Install the equivalent packages via pacman/yay:

```bash
# Core tools
sudo pacman -S zsh tmux neovim git fzf ripgrep fd bat tree jq starship zoxide

# Development
sudo pacman -S go nodejs npm python ruby rust

# Optional: AUR packages (using yay)
yay -S asdf-vm zplug
```

**Note:** Some macOS-specific tools (Hammerspoon, reattach-to-user-namespace) are not available on Linux. See [Platform Differences](#platform-differences) for alternatives.

### 3. Post-Installation

```bash
# Set zsh as default shell
chsh -s $(which zsh)

# Bootstrap Neovim plugins (run nvim, Packer will prompt to install)
nvim +PackerSync

# Source tmux config
tmux source-file ~/.tmux.conf
```

## What's Included

| Tool | Description | Config Location |
|------|-------------|-----------------|
| **zsh** | Shell with zplug + prezto modules | `~/.zshrc`, `~/.zprofile` |
| **Neovim** | Editor with LSP, Treesitter, Telescope | `~/.config/nvim/` |
| **tmux** | Terminal multiplexer (prefix: `Ctrl+Space`) | `~/.tmux.conf` |
| **Alacritty** | GPU-accelerated terminal | `~/.config/alacritty/` |
| **Git** | Version control with delta pager | `~/.gitconfig` |
| **Starship** | Cross-shell prompt | (uses defaults) |
| **Hammerspoon** | macOS automation (app hotkeys) | `~/.hammerspoon/` |
| **ASDF** | Runtime version manager | `~/.tool-versions` |

### Key Bindings

**Shell:**
- `Ctrl+R` - FZF history search
- `Ctrl+T` - FZF file search
- `cd` - Enhanced with zoxide (frecency-based)

**Tmux (prefix: `Ctrl+Space`):**
- `prefix + c` - New window
- `prefix + "` - Split horizontal
- `prefix + %` - Split vertical
- `Ctrl+h/j/k/l` - Navigate panes (vim-aware)
- `prefix + r` - Reload config

**Neovim:**
- `<leader>` is `\` (backslash)
- `<leader>ff` - Find files (Telescope)
- `<leader>fg` - Live grep
- `gd` - Go to definition (LSP)
- `K` - Hover documentation

### Aliases

```bash
v        # nvim
cz       # chezmoi
av       # aws-vault
dc       # docker-compose
tn       # tmux new-session -s
ta       # tmux attach-session -t
tl       # tmux list-sessions
```

## Syncing & Updating

### Pull Latest Changes

```bash
# Fetch and apply updates from remote
chezmoi update

# Or step by step:
chezmoi git pull
chezmoi diff
chezmoi apply
```

### Edit Configuration

```bash
# Edit a dotfile (opens in $EDITOR)
chezmoi edit ~/.zshrc

# Edit and immediately apply
chezmoi edit --apply ~/.zshrc

# Or edit directly in source directory
chezmoi cd
# make changes...
chezmoi apply
```

### Push Changes

```bash
# From anywhere
chezmoi cd
git add -A
git commit -m "Update config"
git push

# Or use the alias
cz cd && git add -A && git commit -m "Update" && git push
```

### Re-apply After Upstream Changes

```bash
chezmoi update --verbose
```

## Templates

This repo uses chezmoi templates for environment-specific configuration:

- `dot_gitconfig.tmpl` - Injects `GITHUB_TOKEN` from environment for private repo access

Set required environment variables before applying:

```bash
export GITHUB_TOKEN="your-token-here"
chezmoi apply
```

Alternatively, store secrets in `~/.secret` (sourced by `.zshrc`, excluded from git).

## Platform Differences

| Feature | macOS | Arch Linux |
|---------|-------|------------|
| Package manager | Homebrew | pacman/yay |
| Clipboard (tmux) | `pbcopy` | `xclip` or `wl-copy` |
| App launcher | Hammerspoon | - |
| Font install | `brew cask` | `pacman` / AUR |
| ASDF location | `$(brew --prefix asdf)` | `/opt/asdf-vm` |

**Arch-specific adjustments needed:**
1. Update `~/.zshrc` zplug path: `/usr/share/zplug` instead of Homebrew path
2. Replace `reattach-to-user-namespace` with `xclip` in tmux config
3. Remove/replace Hammerspoon config

## Troubleshooting

### Neovim plugins not loading
```bash
nvim +PackerSync +qall
nvim +PackerCompile +qall
```

### zplug not found
```bash
# macOS
brew install zplug

# Arch
yay -S zplug
# Then update ZPLUG_HOME in .zshrc
```

### ASDF shims not working
```bash
asdf reshim
```

### Fonts not rendering correctly
Install a Nerd Font:
```bash
# macOS
brew install --cask font-hack-nerd-font

# Arch
sudo pacman -S ttf-hack-nerd
```

## File Structure

```
dotfiles/
├── Brewfile                    # Homebrew dependencies
├── dot_config/
│   ├── nvim/                   # Neovim (Lua config)
│   ├── alacritty/              # Terminal emulator
│   └── sqls/                   # SQL LSP
├── dot_hammerspoon/            # macOS automation
├── dot_local/share/dotfiles/   # Documentation
├── dot_zshrc                   # Shell config
├── dot_zprofile                # Shell environment
├── dot_tmux.conf               # Tmux config
├── dot_gitconfig.tmpl          # Git config (template)
├── dot_gitignore               # Global gitignore
└── dot_tool-versions           # ASDF versions
```

## License

Personal configuration files. Use at your own risk.
