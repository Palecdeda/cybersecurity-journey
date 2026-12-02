## Bandit 10-11

**Task** 
The password for the next level is stored in the file `data.txt`, which contains base64 encoded data.

**Commands used** 
`cat data.txt | base64 -d`

**What I learned**
- **Base64** is not encryption; it's an encoding scheme. It converts binary data into ASCII text characters (A-Z, a-z, 0-9, +, /) so it can be safely transmitted over text-based protocols (like email or HTTP).
- `base64 -d` (or `base64 --decode`) is used to decode the Base64 string back into its original text.
- The pipe `|` is used to pass the contents of the file directly to the `base64` command.

