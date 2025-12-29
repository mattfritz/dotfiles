# Backlog

Improvement tasks and known issues for the dotfiles repository.

## Existing TODOs (from codebase)

These TODOs were found in the source files using `grep -rE "TODO|FIXME" .`

### Git Configuration

- [ ] **3-way merge diff setup** (`dot_gitconfig.tmpl:51`)
  - Reconfigure vimdiff to use Fugitive for 3-way merge
  - Currently commented out, needs testing with new setup

### Tmux

- [ ] **Cross-platform clipboard support** (`dot_tmux.conf:56-58`)
  - Current: macOS-only using `reattach-to-user-namespace pbcopy`
  - Needed: Support `xclip`/`xsel` for Linux, `wl-copy` for Wayland
  - Options: chezmoi template, shell helper function, or alias

- [ ] **tmux-power location** (`dot_tmux.conf:100`)
  - Clone tmux-power to better location (e.g., `~/.local/share/tmux/`)
  - Currently sources from `~/.tmux-power`

- [ ] **Embed statusline script** (`dot_tmux.conf:104-106`)
  - Consider embedding the bash script instead of sourcing external file
  - Commented script at end of file shows the approach

### Neovim

- [ ] **Convert mappings to Lua** (`dot_config/nvim/lua/mappings.lua:1`)
  - Currently uses `vim.cmd` with vimscript
  - Should use `vim.keymap.set()` for native Lua mappings

- [ ] **Normal mode visual block remap** (`dot_config/nvim/lua/mappings.lua:19`)
  - Add `Ctrl+q` remap for visual block in normal mode too

- [ ] **Review netrw settings** (`dot_config/nvim/lua/options.lua:46`)
  - Verify if netrw is still needed with current file explorer setup

- [ ] **Migrate autocmds to Lua** (`dot_config/nvim/lua/options.lua:73`)
  - Use `nvim_create_autocmd` (available since 0.7.0)
  - Currently using `vim.cmd` with vimscript autocmds

- [ ] **fzf-lua enhancements** (`dot_config/nvim/lua/plugins.lua:52`)
  - Add functionality from [ibhagwan/nvim-lua](https://github.com/ibhagwan/nvim-lua/tree/main/lua/plugins/fzf-lua)

- [ ] **Treesitter indentation** (`dot_config/nvim/lua/plugins/treesitter.lua:7`)
  - Re-enable `indent.enable` when indentation bugs are fixed upstream

- [ ] **cmp highlight groups** (`dot_config/nvim/lua/plugins/cmp.lua:15`)
  - Add highlight types: class, module, snippet, field, etc.
  - Same TODO in `cmp-new.lua:14`

- [ ] **Extract autopairs config** (`dot_config/nvim/lua/plugins/cmp.lua:222`)
  - Move autopairs setup to its own file if it grows
  - Same TODO in `cmp-new.lua:134`

- [ ] **Projectionist projections** (`dot_config/nvim/lua/plugins/projectionist.lua:1`)
  - Add projections for React, Ember, and other frameworks

- [ ] **vim-test Docker detection** (`dot_config/nvim/lua/plugins/vim-test.lua:5`)
  - Check for specific repo (by path, git remote, app names) to auto-configure Docker test strategy

---

## New Improvements

### High Priority

- [ ] **Cross-platform chezmoi templates**
  - Convert hardcoded macOS paths to templates
  - Files to template:
    - `dot_zshrc` (zplug path, brew paths, ASDF path)
    - `dot_tmux.conf` (clipboard commands)
  - Use `{{ if eq .chezmoi.os "darwin" }}` conditionals

- [ ] **Migrate Packer to lazy.nvim**
  - Packer is unmaintained
  - lazy.nvim offers better performance (lazy loading)
  - Migration guide: https://github.com/folke/lazy.nvim#-migration-guide

- [ ] **Add `.chezmoiignore`**
  - Explicitly ignore repo-only files
  - Prevent accidental sync of dev files

### Medium Priority

- [ ] **Starship configuration**
  - Add custom `starship.toml` instead of using defaults
  - Configure prompt segments for current workflow

- [ ] **ASDF to mise migration**
  - Consider migrating from ASDF to [mise](https://mise.jdx.dev/) (faster, Rust-based)
  - Drop-in replacement with better performance

- [ ] **Neovim LSP improvements**
  - Add more language servers (Python, Docker, YAML)
  - Configure formatting on save
  - Add null-ls or conform.nvim for formatters/linters

- [ ] **Modular zsh configuration**
  - Split `dot_zshrc` into multiple files
  - Separate: aliases, functions, plugins, paths
  - Use `~/.config/zsh/` structure

- [ ] **Add chezmoi hooks**
  - `run_after_` scripts for post-apply tasks
  - Auto-run `brew bundle` on macOS
  - Auto-install zplug plugins

### Low Priority

- [ ] **Alacritty to modern config**
  - Migrate from YAML to TOML (Alacritty 0.13+)
  - Add OS-specific settings via imports

- [ ] **Git hooks**
  - Add pre-commit hooks for dotfiles validation
  - Lint shell scripts with shellcheck

- [ ] **Documentation improvements**
  - Add screenshots/GIFs of terminal setup
  - Document key bindings more comprehensively

- [ ] **Secrets management**
  - Consider chezmoi's built-in secret management
  - Or integrate with 1Password CLI / Bitwarden CLI

---

## Automation & Tooling

### TODO/FIXME Grep Script

Add a script to find all TODOs in the repository:

```bash
#!/usr/bin/env bash
# scripts/find-todos.sh
grep -rn --include="*.lua" --include="*.sh" --include="*.zsh" \
  --include="*.conf" --include="*.tmpl" --include="*.yml" \
  -E "(TODO|FIXME|XXX|HACK):" . | grep -v "node_modules"
```

### Agentic Claude Integration

Future integration with Claude for dotfile management:

- [ ] **Claude Code skills**
  - Create custom skills for dotfile operations
  - Skill: Add new package to Brewfile
  - Skill: Create new Neovim plugin config
  - Skill: Template a file for cross-platform

- [ ] **Claude Code tasks**
  - Automated code review for config changes
  - Suggest improvements based on best practices
  - Validate config syntax before apply

- [ ] **Claude Code hooks**
  - Pre-commit validation
  - Post-change documentation updates
  - Automatic BACKLOG.md updates when TODOs added

---

## Completed

_Move items here when done_

- [x] Create README.md with installation documentation
- [x] Create CLAUDE.md with repo context
- [x] Create BACKLOG.md (this file)
- [x] Set up documentation in `~/.local/share/dotfiles/docs/`
