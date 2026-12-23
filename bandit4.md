# OverTheWire Bandit - Level 4

## Objective

Find which of the files inside `~/inhere` contains human-readable text to obtain the password for `bandit5`.

## Solving the Problem

1. First, enter the `inhere` directory and list the files contained within it, just as in the previous level.

   ```bash
   cd ~/inhere
   ls
   ```

   There are ten files here, with names starting with a hyphen: `-file00` through `-file09`. I assumed one of them would contain the password.

2. Identify which file is a text file using the command `file ./-file*`. To be honest, this took a bit of thinking!

   Since the filenames begin with a hyphen—much like in the first level—I used the `./` prefix to ensure the shell (or the `file` command) wouldn't mistake them for options or flags. I also used the wildcard `*` to include all files matching the pattern `-file*` (from 0 to 9):

   ```bash
   file ./-file*
   ```

   Among the results—most of which were identified as binary data—`./-file07` stood out as containing human-readable text (`ASCII text`).

## Conclusion
- In this level, I learned how to filter through all the files in a directory using `file ./-file*` to determine which one contained ASCII text. It definitely required some thought—realizing that I could use the `*` wildcard was the key!