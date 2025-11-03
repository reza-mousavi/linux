# Bash Scripting

There is a list of shell interpreters:

- /etc/shells
- /bin/sh,  /bin/bash, /bin/tcsh, /bin/csh, /bin/ksh, /bin/zsh

## Script file content

```bash
#!/bin/bash  ## #!, is often called a shebang
find . -name "*.c" -ls
```

## Calling Script

- Making Script executable
  - `chmod +x script.sh` — Make script executable
  - `./script.sh` — Run script
- Read Input
  - `read var` — Read user input
  - `echo The name given was :$name`
- Return value echo $?
- Splitting long line over multiple lines # concatenation operator (\), the backslash character
- Combining commands
    - ; running multiple commands
    - || or
    - && and
- Execute command and ger result $( )
  - ls /lib/modules/$(uname -r)/


## Parameters

- `$0`	Script name
- `$1`	First parameter
- `$2, $3, etc.`	Second, third parameter, etc.
- `$*`	All parameters
- `$#`	Number of arguments

## Writring Custom Functions

```bash
functions
display () {
    echo "This is a sample function that just displays a $1"
}

display reza
```

## Code Snippets

Make sure there is at least one argument

```bash
if [ $# -eq 0 ] ; then
    echo "Usage: $0 argument"
    exit 1
fi
```

Make sure directory exists

```bash
[[ -d $NEW_DIR ]] && exit
```

Check number equals

```bash
if [ $ans -eq 1 ]
then
    export EVAR="Yes"

fi
```

Check file exists

```bash
if [ -f "$1" ]
```

Check String equality

```bash
[[ "$name" == "reza" ]]
```

Checking file has specific attributes

```bash
[[ -x /etc/passwd ]] #Checking the file exists
-e file	# Checks if the file exists
-d file	# Checks if the file is a directory
-f file	# Checks if the file is a regular file (i.e., not a symbolic link, device node, directory, etc.)
-s file	# Checks if the file is of non-zero size
-g file	# Checks if the file has sgid set
-u file	# Checks if the file has suid set
-r file	# Checks if the file is readable
-w file	# Checks if the file is writable
-x file	# Checks if the file is executable
[ $number1 -gt $number2 ] # greater than
```


- `$0, $1, $*` — Script parameters
- `ls /lib/modules/$(uname -r)/` — Command substitution
- `if [ condition ]; then ... fi` — Conditional statement
- `for var in list; do ... done` — For loop
- `while [ condition ]; do ... done` — While loop
- `case var in ... esac` — Case statement
- `[[ -f file ]]` — Test if file exists
- `[ $a -eq $b ]` — Numeric comparison
- `[[ "$a" == "$b" ]]` — String comparison
- `len=${#str}` — String length
- `ls -lR /tmp > /dev/null` — Discard output


## Operators

### Boolean

- &&	AND	The action will be performed only if both the conditions evaluate to true
- ||	OR	The action will be performed if any one of the conditions evaluate to true
- !	    NOT	The action will be performed only if the condition evaluates to false

### Numeric Operators

-eq	Equal to
-ne	Not equal to
-gt	Greater than
-lt	Less than
-ge	Greater than or equal to
-le	Less than or equal to

### String operation

```bash
- [[ string1 > string2 ]]	# Compares the sorting order of string1 and string2
- [[ string1 == string2 ]]	# Compares the characters in string1 with the characters in string2
- myLen1=${#string1}	# Saves the length of string1 in the variable myLen1
-  ${string:0:n}  #substring
- [ -z "$str1" ] # Zero length
- length len1=${#str1}
```

## Constructs

### Conditions

Single Line
```bash
if TEST-COMMANDS; then CONSEQUENT-COMMANDS; fi
```

Nested if/esle
```bash
if else
then
  statements
elif
  statement
else
  statements
fi
```

Short form, oneliner
```bash
[[ -f /etc/passwd ]]
```

### Case Statement

```bash
case $month in

    1)  echo "January" ;;
    2)  echo "February" ;;
    3)  echo "March" ;;
    4)  echo "April" ;;
    5)  echo "May" ;;
    6)  echo "June" ;;
    7)  echo "July" ;;
    8)  echo "August" ;;
    9)  echo "September" ;;
    10) echo "October" ;;
    11) echo "November" ;;
    12) echo "December" ;;
    *)
        echo "Error. No month matches: $month"
        echo "Please pass a number between 1 and 12."
        exit 2
        ;;
esac
```

### Loop

For Loop
```bash
for variable-name in list
do
    execute one iteration for each item in the list until the list is finished
done
```

While Loop
```bash
while condition is true
do
    Commands for execution
    ----
done
```

### Discarding Output

```bash
ls -lR /tmp > /dev/null # output only
ls -lR /tmp >& /dev/null # output and error
```

# Utilities

## Alias

Is used to shorten long, frequently used commands
- `alias`
- `unalias`

