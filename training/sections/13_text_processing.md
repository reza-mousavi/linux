# Text Processing

The are many command line tools available in Linux for processing and manipulating text files.

However, it should be clear on what is required to be achieved before selecting a tool for the job. 

- String Concatenation
- Reading and Writing Files
- Searching for Patterns
- Substituting Text
- Formatting Text
- Generating Reports

## String Concatenation and File Display

- cat
  - `cat file1 file2` —	Concatenate multiple files and display the output
  - `cat file1 file2 > newfile` —	Combine multiple files and save the output into a new file
  - `cat file >> existingfile` —	Append a file to the end of an existing file
  - `cat > file` —	Any subsequent lines typed will go into the file, until CTRL-D is typed
  - `cat >> file`—	Any subsequent lines are appended to the file, until CTRL-D is typed
  - `cat > <filename> << EOF`— A new file is created and you can type the required input. To exit, enter EOF at the beginning of a line.
-  echo
  - `echo string > newfile` —	The specified string is placed in a new file
  - `echo string >> existingfile` —	The specified string is appended to the end of an already existing file
  - `echo $variable` —	The contents of the specified environment variable are displayed
	

## Large file

The following commands are useful for viewing large files:
- `less` — Pagination over files
- `head` — First rows of the file
  - `head –n 5 /etc/default/grub`
  - `head –5 /etc/default/grub`
- `tail` — Last rows of the file
  - `tail –n 5 /etc/default/grub`
  - `tail –5 /etc/default/grub`

## Text Substitution and Pattern Matching
- `cut -d 'delimiter' -f field_number file` — Extract specific fields from file
  - `cut -c 1-5 file` — Extract first 5 characters of each line
  - `cut -d ':' -f 1 /etc/passwd` — Extract first field (username) from /etc/passwd
  - `cut -d ',' -f 2 file` — Extract second field from a comma-separated file
- `sed 's/pattern/replace/' file` — Replace text in file
  - `sed -e command <filename>`
  - `sed -f scriptfile <filename>`
  - `echo "I hate you" | sed s/hate/love/`
  - `sed s/pattern/replace_string/ file` Substitute first string occurrence in every line
  - `sed s/pattern/replace_string/g file` Substitute all string occurrences in every line
  - `sed 1,3s/pattern/replace_string/g file` Substitute all string occurrences in a range of lines
  - `sed -e 's/01/JAN/' \
        -e 's/02/FEB/' \
        -e 's/03/MAR/' \
        -e 's/12/DEC/'`
  - `sed -e 's:01:JAN:g'`  # you can use any other character
- `awk '{ print $0 }' file` — Print file contents
  - `awk '{ print $0 }' /etc/passwd`	Print entire file
  - `awk -F: '{ print $1 }' /etc/passwd`	Print first field (column) of every line, separated by a colon`
  - `awk -F: '{ print $1 $7 }' /etc/passwd`	Print first and seventh field of every line`
- `paste file1 file2` — Merge files line by line, you can specify delimiters
  - `paste -d ',' file1 file2` —	Merge files with comma delimiter
- `join` — Similar to paste but merges based on common field
- `split`
- `grep pattern file` — Search for pattern in file
  - `grep [pattern] <filename>`	Search for a pattern in a file and print all matching lines
  - `grep -v [pattern] <filename>`	Print all lines that do not match the pattern
  - `grep [0-9] <filename>`	Print the lines that contain the numbers 0 through 9
  - `grep -C 3 [pattern] <filename>`	Print context of lines (specified number of lines above and below the pattern) for matching the pattern. Here, the number of lines is specified as 3
  - `grep -e` # regular expression
- `strings file` — Extract printable strings from binary
- `tr 'a-z' 'A-Z' < file` — Translate characters
  - `tr abcdefghijklmnopqrstuvwxyz ABCDEFGHIJKLMNOPQRSTUVWXYZ` # convert lower to upper
  - `tr '{}' '()' < inputfile > outputfile`	# braces to paranthesis
  - `echo "This is for testing" | tr [:space:] '\t'`	# whitespace to tab
  - `echo "the geek stuff" | tr -d 't'`	Delete specified characters using -d option
  - `tr -s '\n' ' ' < file.txt`
- `tee file` — Write output to file and display
- `sort file` — Sort lines in file
  - `sort filename`
  - `sort -r filename`
  - `cat file1 file2 | sort`
- `uniq file` — Remove duplicate lines

