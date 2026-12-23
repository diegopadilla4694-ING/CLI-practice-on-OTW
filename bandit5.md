# OverTheWire Bandit - Level 5

## Objective
Locate a file that contains the password, has a size of 1033 bytes, and is not executable.

## Solving the Problem

1. I found this challenge quite difficult from the start; I even had to do some independent research to learn how to use the `file` command.

```bash
file */{.,}* | grep -i "ASCII text" | grep -v "with very long lines"
```

- `file */`: I used this to instruct the `file` command to begin searching for files within the subdirectories of my current location.
- `{.,}*`: This part was the most challenging to grasp. The `{}` syntax allows for a combination of patterns, enabling me to interact with files inside directories—specifically `*/.*` (which includes hidden files, as well as `.` and `..`) and `*/*` (files within the subdirectories of the current directory).
- `grep -i "ASCII text"`: I used this to filter the output, keeping ONLY files identified as "ASCII text," regardless of case.
- `grep -v "with very long lines"`: Finally, I excluded "junk" files that contained extremely long lines, as they were not what I needed.

2. I used the following command to determine the size of each file in bytes (via `du`) and then filtered for the specific file that is 1033 bytes in size.

```bash
du -a -b | grep "1033"
```

- `du -a -b`: This searches for files starting from the current directory. The `-b` flag displays the size of each file in bytes, and the `-a` flag ensures that hidden files are included.
- `grep "1033"`: This filters the results, matching any entry that contains "1033"—which, in this case, identifies the file with the specific size I am looking for. ## Conclusions

- Do some research and discover that it is possible to locate regular files of exactly `1033` bytes (`c` = bytes):

```bash
find . -type f -size 1033c
```

- `find`: Traverses the directory tree and evaluates conditions for every item it encounters.

 — `.`: The starting point—your current directory (e.g., `~/inhere`). Unlike `*`, it descends into all existing levels of the directory tree.

- `type f`: Filters for regular files only, excluding directories, symbolic links, or sockets that aren't needed.

- `size 1033c`: Checks for an exact size of 1033. The `c` stands for bytes, which is useful when searching by byte size.

2. Verify the type and content of the candidate files (preserving spaces and hyphens):

```bash
find . -type f -size 1033c -exec file {} +
find . -type f -size 1033c -exec head -n 20 {} +
```

- `-exec`: Tells Linux to run a specific command on whatever is found.
- `{}`: A placeholder where `find` inserts the paths of the files it discovers.
- `+`: Processes all the found files in a single batch (more efficient than handling them one by one).



## Key Takeaways

- If all candidate files are identified as `ASCII text`, you should switch your criteria (e.g., by using file size in bytes, line length, or permissions). In this specific case, there were about 20 files identified as `ASCII text`, but only 7 were smaller, and only one was the correct file.