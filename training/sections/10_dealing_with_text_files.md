# Dealing with Text Files

## Text Editors

There are multiple ways to create and edit text files in Linux:
- Using Commands
- GUI
- Using Command Line

### Commands
- `echo "Hi" > myfile.txt` — Create/overwrite file with text
- `echo "Hi" >> myfile.txt` — Append text to file
- `cat << EOF > myfile` — Write multiple lines to file
  - cat << EOF > myfile
  - line one
  - line two
  - EOF

### Command Line

- `vi file` — Edit file with vi editor
- `vim file` — Edit file with vim editor
- `vimtutor` — Launch vim tutorial
- vi modes
    - command
    - insert, type i
    - line, type :
    - search /pattern, ?pattern

## Vi Commands

- a	—   Append text after cursor; stop upon Escape key
- A	—   Append text at end of current line; stop upon Escape key
- i	—   Insert text before cursor; stop upon Escape key
- I	—   Insert text at beginning of current line; stop upon Escape key
- o	—   Start a new line below current line, insert text there; stop upon Escape key
- O	—   Start a new line above current line, insert text there; stop upon Escape key
- r	—   Replace character at current position
- R	—   Replace text starting with current position; stop upon Escape key
- x	—   Delete character at current position
- Nx —	Delete N characters, starting at current position
- dw —	Delete the word at the current position
- D	 —  Delete the rest of the current line
- dd —	Delete the current line
- p	— Paste at the current position the yanked line or lines from the buffer
- u	 — Undo the previous operation
- Ndd or dNd —	Delete N lines
- yy —	Yank (copy) the current line and put it in buffer
- Nyy or yNy —	Yank (copy) N lines and put it in buffer
