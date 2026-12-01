## Bandit 5-6 

**Task**

Find the password for the next level in a file somewhere under the `inhere` directory that has the following properties:
- human-readable
- 1033 bytes in size
- not executable

**Commands used**

`find . -type f -size 1033c ! -executable`


**What I learned**

The `find` command is one of the most powerful tools in Linux. It searches for files and directories based on specific criteria.
 
`-type f` means we are looking for a file, not a directory.
 
`-size 1033c` means the size is exactly 1033 bytes (`c` stands for bytes).
 
`! -executable` means the file is NOT executable (the `!` is a negation).

## Bandit 6-7

**Task** 
Find the password for the next level in a file somewhere on the server that has the following properties:
- owned by user `bandit7`
- owned by group `bandit6`
- 33 bytes in size

**Commands used** 
`find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`

**What I learned**

To search the entire file system, we use `/` as the starting path.

`-user bandit7` and `-group bandit6` filter files by their owner and group.

 `2>/dev/null` is a very important trick. It redirects error messages (like "Permission denied") to a black hole (`/dev/null`), so they don't flood your screen and hide the actual result.

 ## Bandit 7-8

**Task** 
The password for the next level is stored in the file `data.txt` next to the word `millionth`.


**Commands used** 
`grep "millionth" data.txt`

**What I learned**
- The `grep` command is used to search for specific text patterns (strings) inside files. It prints the lines that contain the match.

- `data.txt` might be a huge file with millions of lines, but `grep` works instantly, saving you from reading it manually.

## Bandit 8-9

**Task / Задача:** 
The password for the next level is stored in the file `data.txt` and is the only line of text that occurs only once.

**Commands used** 
`sort data.txt | uniq -u`

**What I learned**
- The `sort` command sorts the lines of a text file alphabetically. `uniq` needs sorted input to work correctly.

- The `uniq` command filters out repeated lines. The `-u` flag (unique) tells it to show ONLY the lines that appear exactly once.
  
- The pipe symbol `|` (pipeline) takes the output of the command on the left (`sort`) and uses it as the input for the command on the right (`uniq`).

- ## Bandit 9-10

**Task** 
The password for the next level is stored in the file `data.txt` in one of the few human-readable strings, preceded by several `=` characters.


**Commands used** 
`strings data.txt | grep "==="`

**What I learned**
- The `strings` command is used to extract human-readable text from binary files. It ignores all the unreadable "garbage" (binary data).
  
- We pipe (`|`) the output of `strings` into `grep` to filter only the lines that contain `===`.
  
  
 
  


