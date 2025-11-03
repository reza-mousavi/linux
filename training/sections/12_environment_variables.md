# Environment Variables

- `env` — List environment variables
- `set` — Set shell variable
- `export VAR=value` — Export variable to environment and subsequent child processes
  - run `export a=back`
  - add `export a=back` to  ~/.bashrc
  - run before command # `A=B command`
- `echo $HOME` — Show home directory
- `PATH` — Executable search path, :path1:path2
- `history` — Show command history
  - This information is stored in ~/.bash_history

## Most Common Environment Variables

- HOME — Home directory of the current user
- SHELL — Path to the current user's shell
- USER — Current logged-in user
- PATH — Directories to search for executable files
- PWD — Present working directory
- LANG — System language and locale settings
- TERM — Type of terminal in use
- PS1 — Primary command prompt string
- PS2 — Secondary command prompt string
- HOSTNAME — Name of the host system
