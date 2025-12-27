# Git Subcommands

Custom git subcommands.

## How it works

Git automatically searches your PATH for executables named `git-<name>`. When you run `git foo`, git looks for `git-foo` in PATH and executes it. That's it - any `git-<name>` script in PATH becomes `git <name>`.

## Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/OhadRubin/git-subcommands.git ~/git-subcommands
   ```

2. Add to PATH in your shell rc file (`~/.bashrc` or `~/.zshrc`):
   ```bash
   export PATH="$HOME/git-subcommands:$PATH"
   ```

3. Make scripts executable:
   ```bash
   chmod +x ~/git-subcommands/git-*
   ```

4. Reload shell:
   ```bash
   source ~/.zshrc  # or ~/.bashrc
   ```

## Commands

### `git branches`

List branches like VS Code's branch picker - shows branch name, relative time, author, commit hash, and message.

```
$ git branches

branches
--------
main 6 days ago
  Ohad Rubin • f971a81 • Update sampling checkpoint logic

remote branches (origin)
------------------------
origin/feature 1 hour ago
  Philipp Moritz • ed0bd35 • use dataclasses to avoid validation overhead
```

Shows local branches and origin remote branches (excludes upstream).
