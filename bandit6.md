# OverTheWire Bandit - Level 6

## Objective

Locate the password for the next level, which is stored somewhere on the server and has the following properties: owned by user `bandit7`, owned by group `bandit6`, and 33 bytes in size.

## Solving the problem

1. To be honest, this challenge was a bit more complicated because the file was hidden somewhere on the Bandit server—starting from the root—without specifying a directory or any other hints.

```bash
find . -type f -size 33c -exec ls -la {} + 2>/dev/null | grep -iE "/bandit7*.password"
```

`find . -type f -size 33c`: I use this part of the command to search—starting from my current directory—for a file that is 33 bytes in size (specified by `-size 33c`).

`-exec ls -la {} +`: Here, I use `-exec` to run `ls -la` on all the files found by the `find` command (those that are 33 bytes in size). The `{}` acts as a placeholder for the found files, and the `+` ensures that `ls -la` is executed for each one, allowing me to see the user and group ownership of every file discovered.

`2>/dev/null`: This part of the command discards any errors or "permission denied" messages that aren't useful; it is often referred to as the "Linux black hole."

2. Once all the 33-byte files were found, I had to filter the results to identify the file owned by the user `bandit7`.

`grep -iE "/bandit7*.password"`: I used `grep -iE` to perform the search: `-i` makes the search case-insensitive, and `-E` enables the use of special characters, allowing me to search for `"bandit7*.password"` regardless of case. `"/bandit7*.password"`: Here, I filtered for exactly what I wanted `grep` to return—a file containing the string "bandit7" and ending with "password"—and it returned `/bandit7.password`, which is part of the final result.


## Conclusion

- In conclusion, I learned that `-exec` allows me to run a command (such as `ls -la`) on each of the files that `find` stores in `{}`. This is new to me and highly efficient, as it will save me time when searching for files within the terminal.