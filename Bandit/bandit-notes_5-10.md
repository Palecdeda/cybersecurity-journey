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
  


