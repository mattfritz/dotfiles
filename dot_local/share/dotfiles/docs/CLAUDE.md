# CLAUDE.md

This document provides context for AI assistants working on this dotfiles repository.

## Repository Overview

This is a **chezmoi-managed dotfiles repository** for a developer environment. Primary platform is macOS with planned support for Arch Linux.

### Tech Stack

- **Shell:** zsh with zplug plugin manager (using prezto modules)
- **Editor:** Neovim 0.9.1+ with Lua configuration and Packer plugin manager
- **Terminal:** Alacritty + tmux
- **Version Manager:** ASDF for runtime versions (Go, Node, Python, Ruby, Rust, Java)
- **Package Manager:** Homebrew (macOS), pacman/yay (Arch)

## Chezmoi Conventions

### File Naming

| Prefix | Meaning | Example |
|--------|---------|---------|
| `dot_` | Becomes `.` in target | `dot_zshrc` → `~/.zshrc` |
| `executable_` | Sets executable bit | `executable_dot_tmux-power` |
| `private_` | Sets 0600 permissions | `private.maxfiles.plist` |
| `.tmpl` suffix | Processed as template | `dot_gitconfig.tmpl` |

### Directory Structure

```
dot_config/     → ~/.config/
dot_local/      → ~/.local/
dot_hammerspoon/ → ~/.hammerspoon/
```

### Templates

Templates use Go text/template syntax with chezmoi functions:
- `{{ env "VAR" }}` - Environment variable
- `{{ .chezmoi.os }}` - Target OS (darwin, linux)
- `{{ .chezmoi.arch }}` - Architecture (amd64, arm64)

Current templates:
- `dot_gitconfig.tmpl` - Injects `GITHUB_TOKEN` for private repo HTTPS access

## Key Configuration Files

### Neovim (`dot_config/nvim/`)

```
init.lua           # Entry point, loads all modules
lua/
├── bootstrap.lua  # Packer plugin manager bootstrap
├── options.lua    # Vim options (line numbers, tabs, etc.)
├── mappings.lua   # Key bindings (currently vimscript, TODO: convert to Lua)
├── plugins.lua    # Plugin specifications for Packer
└── plugins/       # Individual plugin configurations
    ├── lspconfig.lua    # LSP server setup
    ├── cmp.lua          # Completion engine
    ├── telescope.lua    # Fuzzy finder
    ├── treesitter.lua   # Syntax highlighting
    └── ...
```

**Plugin Manager:** Packer.nvim (considering migration to lazy.nvim)

**LSP Servers configured:** lua_ls, gopls, tsserver, rust_analyzer, solargraph, terraformls

### Shell (`dot_zshrc`)

- Uses zplug with prezto modules
- Hardcoded Homebrew paths (needs templating for Linux)
- Sources `~/.secret` for credentials (not in repo)
- Starship prompt, zoxide cd replacement

### Tmux (`dot_tmux.conf`)

- Prefix: `Ctrl+Space`
- Vi mode throughout
- Smart pane switching with Neovim awareness (vim-tmux-navigator)
- Custom theme via tmux-power (moon theme)
- macOS clipboard integration via `reattach-to-user-namespace`

### Git (`dot_gitconfig.tmpl`)

- Delta pager with side-by-side diffs
- Patience diff algorithm
- Template-injected GitHub token for HTTPS auth

## Development Guidelines

### Making Changes

1. **Edit via chezmoi** (recommended):
   ```bash
   chezmoi edit ~/.zshrc
   chezmoi apply
   ```

2. **Or edit source directly:**
   ```bash
   chezmoi cd
   # edit files
   chezmoi apply
   ```

3. **Test before committing:**
   ```bash
   chezmoi diff  # Preview changes
   chezmoi apply --dry-run  # Dry run
   ```

### Adding New Dotfiles

```bash
chezmoi add ~/.config/newapp/config.toml
# Creates: dot_config/newapp/config.toml
```

### Creating Templates

For OS-specific or secret-dependent configs:

```bash
chezmoi add --template ~/.config/app/config
# Edit to add template logic:
# {{ if eq .chezmoi.os "darwin" }}
# macos-specific
# {{ else }}
# linux-specific
# {{ end }}
```

### Testing on Fresh System

```bash
# In a VM or container
chezmoi init --apply $GITHUB_USERNAME
```

## Gotchas & Known Issues

1. **zplug path is hardcoded** to Homebrew location - breaks on Linux
2. **tmux clipboard** uses macOS-only `pbcopy` - needs `xclip` fallback
3. **Hammerspoon** is macOS-only - no Linux equivalent configured
4. **ASDF path** assumes Homebrew installation
5. **Neovim mappings.lua** still uses vimscript `vim.cmd` - should convert to native Lua
6. **Packer** is unmaintained - consider migrating to lazy.nvim

## File Locations After Apply

| Source | Target |
|--------|--------|
| `dot_zshrc` | `~/.zshrc` |
| `dot_config/nvim/` | `~/.config/nvim/` |
| `dot_tmux.conf` | `~/.tmux.conf` |
| `dot_gitconfig.tmpl` | `~/.gitconfig` |
| `dot_local/share/dotfiles/docs/` | `~/.local/share/dotfiles/docs/` |

## Common Tasks

### Add a new Neovim plugin

1. Add to `dot_config/nvim/lua/plugins.lua`
2. Create config in `dot_config/nvim/lua/plugins/pluginname.lua`
3. Require config from plugins.lua or init.lua
4. Run `:PackerSync` in Neovim

### Add a new shell alias

Edit `dot_zshrc`, add alias, run `chezmoi apply`, source `.zshrc`

### Update Homebrew snapshot

```bash
brew bundle dump --force --file=$(chezmoi source-path)/Brewfile
chezmoi add ~/Brewfile  # if not already tracked
```

### Add OS-specific configuration

Convert file to template (`.tmpl` suffix) and use:
```go
{{ if eq .chezmoi.os "darwin" }}
# macOS config
{{ else if eq .chezmoi.os "linux" }}
# Linux config
{{ end }}
```

## Future Plans

See [BACKLOG.md](./BACKLOG.md) for planned improvements including:
- Cross-platform template support
- Migration to lazy.nvim
- Agentic Claude integration for dotfile management
