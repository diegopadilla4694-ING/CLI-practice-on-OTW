# OverTheWire Bandit — Level 1

## Level Context
In this level, the objective is to read a file named `-` located in the `bandit1` home directory to retrieve the password for the next level. This was an interesting challenge, as the `-` character is typically used in Linux to denote command-line flags or to represent standard input (`stdin`) in the terminal.

## Problem-Solving Process
1. I initially tried using `file -` to inspect the file, but the terminal remained blank, effectively opening `stdin` and allowing me to type arbitrary text.

2. I realized that, in this context, Linux interprets `-` not as a reference to a file named `-`, but as the **standard input (`stdin`)** of the current terminal session:
   - Entering nothing or a very short string resulted in the message: `/dev/stdin: very short file (no magic)`.
   - Typing `1234` resulted in: `/dev/stdin: ASCII text` (the system analyzed the input on the fly without saving it)—a useful detail I hadn't encountered before.

## Final Solution
1. I verified the files in the current directory:
   ```bash
   ls -la
   ```
2. I used an explicit path (`./-`) to force the `file` command to read the actual file rather than `stdin`. I hadn't realized this was possible, so it was a new discovery:
   ```bash
   file ./-
   ```
   Output:
   ```text
   ./-: ASCII text
   ```
3. I read the file's contents using the same path:
   ```bash
   cat ./-
   ```

   And found the password.

## Conclusions
- `file -` is not the same as `file ./-`.
- For files whose names begin with `-`, you can also use the command `cat -- -`.