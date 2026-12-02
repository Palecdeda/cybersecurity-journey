
## Bandit 10-11

**Task** 
The password for the next level is stored in the file `data.txt`, which contains base64 encoded data.

**Commands used** 
`cat data.txt | base64 -d`

**What I learned**
- **Base64** is not encryption; it's an encoding scheme. It converts binary data into ASCII text characters (A-Z, a-z, 0-9, +, /) so it can be safely transmitted over text-based protocols (like email or HTTP).
- `base64 -d` (or `base64 --decode`) is used to decode the Base64 string back into its original text.
- The pipe `|` is used to pass the contents of the file directly to the `base64` command.

## Bandit 11-12

**Task** 
The password for the next level is stored in the file `data.txt`, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions (ROT13).
**Commands used** 
`cat data.txt`, `tr 'A-Za-z' 'N-ZA-Mn-za-m'`

**What I learned**
- **ROT13** is a simple letter substitution cipher that replaces a letter with the 13th letter after it in the alphabet. It's a special case of the Caesar cipher.
- The `tr` (translate) command is used to translate or delete characters. We use it to shift the alphabet by 13 positions.
- **Why ROT13?** Because applying it twice brings you back to the original text (13 + 13 = 26 letters in the alphabet).
 
