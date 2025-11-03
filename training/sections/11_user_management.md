# User Management

**uid**, int, greater than 1000 for normal users
**gid**, int, maintain common privilege

## Configs

- /etc is global
- /etc/profile is read and evaluated
- ~/.bash_profile, ~/.bash_login, ~/.profile, ~/.bashrc (evaluated on every new terminal)

## Commands

- `whoami` — Show current user
- `who` — Show logged-in users

## User Management

- `sudo useradd username` — Add new user
- `sudo userdel username` — Delete user
- `sudo passwd username` — Set user password
  - `cat /etc/passwd` —  containes passwords for the users but not secure nowadays

## Group Management

- `groups username` — Show user's groups
- `sudo groupadd groupname` — Add new group
- `sudo groupdel groupname` — Delete group
  - `cat /etc/group` —  containes groups 

### User Group Assignment

- `usermod -a -G group user` — Add user to group
  - usermod -G rjsquirrel rjsquirrel # Updates all the groups for the given user, can be used for removal also
- `id` — Show user and group IDs
- `groupmod` — What

## Switch User

- `sudo` — Run commands as superuser (root)
- `su` — Switch user to root
- `ssh otheruser@localhost` — Connect to remote server via SSH
  - /etc/known_hosts

## Make student sudoer - Elevating student

- `/etc/sudoers` Contains information about sudo privileges
- `echo "student ALL=(ALL) ALL"` > /etc/sudoers.d/student`  — Grant sudo privileges to 'student'
- `chmod 440 /etc/sudoers.d/student` — Set correct permissions for sudoers file

/var/log/auth.log /var/log/message /var/log/secure may contain information about the user login attempt


## File Permissions

### Permission Model
- UGO, (User, Group, Other)
- RWX, (Read, WRITE, EXECUTE), 4, 2, 1

### Commands

- `chown user file` — Change file owner
- `chown root:root file` — Change file owner
- `chgrp group file` — Change file group
- `chmod 755 file` — Change file permissions
- `chmod uo+x,g-w somefile` — Change file permissions

