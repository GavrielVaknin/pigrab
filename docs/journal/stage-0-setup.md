# Stage 0: Setup (2026-12-06)

## What I set up
- ThinkPad T470 on Debian 13, with git, curl and uv 0.13.13.
- GitHub SSH key with its own file name, `id_ed25519_github`, plus a `~/.ssh/config` entry. `ssh -T git@github.com` confirmed it.
- Private GitHub repo `pigrab`.
- Python project made with `uv init --package`, pinned to Python 3.13, with httpx and typer, and pytest and ruff as dev tools.
- Neovim 0.12.6 with the basedpyright and ruff language servers.

## What went wrong, and the fix
- `uv: command not found`: uv wasn't installed yet. Fix: ran the uv install script and opened a new terminal.
- Ran `uv init` in my home folder instead of `~/code`. Fix: `mv ~/pigrab ~/code/`.
- `git push` said `src refspec main does not match any`. My branch was called `master`. Fix: `git branch -M main`.
- `code: command not found`: VS Code isn't installed. Fix: use Neovim instead.

## What I learned
- `git add` only stages files on my machine. Nothing leaves it until `git push`.
- Commands depend on the folder I'm in, so check with `pwd` first.

## Next
- Set up the Raspberry Pi, then build the first command in pigrab.
