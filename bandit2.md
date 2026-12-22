# OverTheWire Bandit — Level 2

## Objective

Read the contents of the file named `--spaces in this filename--` located in the home directory of `bandit2` to obtain the password for `bandit3`.

## Solving the problem

This problem was not particularly difficult, as it was similar to the one in Level 1; I simply listed the only file visible in the home directory from the terminal.

1. First, I listed all the files or directories present in the home directory.

   ```bash
   ls
   ```

   Output:

   ```text
   --spaces in this filename--
   ```

2. I identified the file type using the `file` command:

   ```bash
   file ./--spaces\ in\ this\ filename--
   ```

   Output:

   ```text
   ./--spaces in this filename--: ASCII text
   ```

3. Finally, I read the contents of the file.

   ```bash
   cat ./--spaces\ in\ this\ filename--
   ```

## Conclusions

* Using quotes: `cat "./--spaces in this filename--"`
* Using `--` to signal the end of command options: `cat -- "--spaces in this filename--"`