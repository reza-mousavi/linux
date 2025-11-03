# Interaction with the System

Interaction can happen through 

- User Interfaces 
- Command Line Interface
- Remote Connection

## User Interfaces on Linux

### Desktop Environments (DEs)

- **GNOME** — Modern, user-friendly desktop environment with GTK-based applications
- **KDE** Plasma — Feature-rich, customizable desktop environment with Qt-based applications
- **XFCE** — Lightweight, fast desktop environment ideal for older hardware
- **MATE** — Traditional desktop environment, fork of GNOME 2

### Managing GUI Sessions
- `sudo systemctl start gdm` — Start GNOME Display Manager (GUI login screen)
- `sudo systemctl stop gdm` — Stop GNOME Display Manager (return to command line)
- `sudo telinit 3` — Switch to multi-user mode (no GUI)
- `sudo telinit 5` — Switch to graphical mode (start GUI)

## Commandline

### Superuser Privileges

Root login is locked on many distributions due to security reasons and is achieved through sudo, su

### Utilities

- `cat file` — Display contents of a file
- `cat file1 file2 > file3` — Concatenate files and write to another file
- `cat > file` — Write input to file until CTRL-D
- `head file` — Show first lines of a file
- `tail file` — Show last lines of a file
- `man command` — Show manual/help for a command

