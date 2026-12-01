# **Bandit 0** 

command: `ssh bandit0@bandit.labs.overthewire.org -p 2220`

ssh(Secure Shell) is used to securely access remote machines. i learned that i need  the host adress, the username and the port number.

password: bandit0

# **Bandit 0-1**

**Task**

Read the contents of the "readme" file in the home directory to find  the password for the next level.

**Commands used**

`ls`, `cat`

**What i learned:**

`ls`-(_list_)- lists the files and  directories in the current folder

`cat` -(_concatenate_) - Reads and outputs the contents of a file to the terminal.


# Bandit 1-2

**Task**
Read the contents of a file named `-` (dash)  in the home directory.

**Commands used**

`ls` `cat./-`

**What i learned**

The dash(`-`) is a special character in the Linux.It usually means " standard "input/output".

If a file is literally named `-`, you cannot  just type `cat-` because  the terminal will wait for your input.

To read it, you must specify  it's path using `./`

# Bandit 2-3

**Task**
Read the contents of the file  with spaces  in the home directory 

**Commands used**

`ls`, `cat` "space in this filename" OR  `cat spaces\ in\ this\ filename `.

In Linux, a space is a separator between commands and arguments.If a filename has spaces, the terminal will think it's two different files.

To read a file with spaces, you must wrap the filename double quotes ("....") or escape each space with backslash(`\ `).

# Bandit 3-4

**Task**

Find the password for the next level in the hidden file in the `inhere` directory.


**Commands used**

`cd inhere`, `ls -la`, `cat .hidden`

In Linux, files that start with a dot(`.`) are hidden by default.They won't show up if you just type `ls`.

To see hidden files, you need to use the `-a` (all) or `la` (long, all) flag with the `ls` command.

The `-1` flag shows more details (permissions, owner, size).

`cd` (change directory) is used to move into a folder.

# Bandit 4-5

**Task**
find the password for the next level in one of the filed in the `inhere` directory.  The password is human-readable.

**Commands used**

`cd inhere`, `ls -ls`, `file ./*`, `cat ./-file07`


**what i learned**

The `file` command is used to determine the type of a file (text, image, binary, etc.). it doesn't rely on the file extension.

The `*` (wildcard) is used to match multiple files. `./*` means "apply the command to all files in the current directory".

-'file07' is a human-readable ASCII text file, which contains the password.
