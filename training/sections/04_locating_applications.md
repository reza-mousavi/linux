# Locating Applications

## Patterns

- `?`    Matches any single character
- `*`    Matches any string of characters
- `[set]`    Matches any character in the set of characters, for example [adf] will match any occurrence of a, d, or f
- `[!set]`    Matches any character not in the set of characters

## Detecting where the command is installed

- `type command` — Show how command would be interpreted
- `which command` — Show path of a command
- `where command` — Show all locations of a command

## Directories

### Working Directory

- `mkdir sampdir` — Create a new directory named 'sampdir'
- `rmdir directory` — Remove empty directory
- `rm -rf dir` — Remove files/directories recursively and forcefully
- `pwd` — Display present working directory
- `cd ~` or `cd` — Change to home directory
- `cd ..` — Change to parent directory
- `cd -` — Change to previous working directory
- `pushd /tmp` — Save directory stack
- `popd` — Restore directory stack
- `ls` — List files in directory
- `ls -a` — List all files including hidden
- `ls -l *file*` — List files matching pattern with details
- `tree` — Show directory tree structure
- `tree -d` — Show directory tree (directories only)
- `df -h` — Show disk space usage in human-readable format
- `du -sh a*` — Show space used for files starting with 'a'

## Files

### Linking Files

- `ln file1 file2` — Create a hard link, the file could be manipulated using either name (Two pointers to the same inode)
- `ln -s file1 file2` — Create a symbolic (soft) link (Pointer)
  - could be used for creating shortcut, pointing to other media, disk, networks

### Working with Files
- `cat file` — Display file contents
  - `cat -n file` — Display file with line numbers
  - `cat file1 file2 > file3` — Concatenate files and write to another file
- `tac file` — Display file contents in reverse
- `less file` — Paginated file viewer
- `tail -n 15 file` — Show last 15 lines of file
- `head -n 15 file` — Show first 15 lines of file
- `wc file` — Count lines, words, bytes in file
- `touch filename` — Create empty file or update timestamp
- `mv source dest` — Move or rename files
- `rm file` — Remove file or directory
  - `rm -f file` — Remove file forcefully
  - `rm -i file` — Remove file interactively
  - `rm -rf dir` — Remove directory recursively and forcefully

### File Streams
- `stdin` — Standard input, channel 0 (keyboard)
- `stdout` — Standard output, channel 1 (terminal)
- `stderr` — Standard error, channel 2 (file)

## IO Redirect and Pipe

IO Redirect

- **Purpose:** Routes input/output/error to/from files
- **Direction:** Between commands and files (storage)
- **Syntax:** Uses >, >>, <<, <, 2>, 2>&1

Pipe

- **Purpose:** Routes output from one command directly to another command
- **Direction:** Between commands (in-memory streaming)
- **Syntax:** Uses |
- **Examples:**

Key Difference

- **Redirect:** Saves/reads data to/from disk (persistent)
- **Pipe:** Streams data between commands in memory (temporary, no intermediate files)

Examples:

- `command < input_file` — Send input file to command
- `command > output_file` — Write output to file
- `command >> output_file` — Append output to file
- `command << CORE_EOF`  — send input to command until CORE_EOF is captured
- `command 2> error_file` — Send error output to file
- `command > all-output-file 2>&1` — Send both output and error to file
- `command1 | command2` — Pipe output from one command to another

## Searching

There two ways for searching for files on linux

- Directory using file where the FS is searched for the given name
  - `locate pattern` — Find files by name using database
  - `sudo updatedb` — Update locate database
- Indirect using locate, where a database is queried
  - `find / -name "pattern"` — Find files by name in real time
  - `find /usr -type d -name gcc` — Find directories named gcc
  - `find /usr -type f -name gcc` — Find files named gcc
  - `find -name "*.swp" -exec rm {} ';'` — Find and remove all .swp files

