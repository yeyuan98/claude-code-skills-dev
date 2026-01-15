## Purpose

When `uv` is not found, assist the user to install `uv` in their system.

## Steps

1. Verify that `uv` is not available with shell. If available, remind user and quit.
2. Determine OS of the user by trying out a few shell commands (see below).
3. Run script to install `uv` (platform-specific, see below).


### Determine User OS

1. Try `uname -s` and you can tell Linux (Linux) / MacOS (Darwin) / Git Bash (MINGW...) / Windows CMD or PowerShell (MSYS_NT...)
2. If `uname` is not recognized, it is Windows. Because certain Windows installations don't have `uname` command.

### Install `uv`

Message the user that you are downloading and starting `uv` installer depending on User OS.

#### OS Linux or MacOS

Use `curl` or `wget` (some systems might not have curl/wget):

`curl -LsSf https://astral.sh/uv/install.sh | sh`
OR
`wget -qO- https://astral.sh/uv/install.sh | sh`

#### OS Windows

Use `irm` with `powershell`:

`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

### What if: procedure failure

If the procedure above didn't work out. Do not try to resolve issues on your own. Message the user that the uv-install workflow failed and then stop.
