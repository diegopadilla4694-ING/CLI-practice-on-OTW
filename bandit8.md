# OverTheWire Bandit - Level 7

## Objective
The goal of this level is to find the password in a file named `data.txt`. The challenge here is that the file is packed with strings of letters and characters that are easily confused with one another.

## Solving the Problem

1. First, I had to do some research; using `grep` wouldn't help at all, as the password was hidden among many similar-looking lines, making it impossible to locate.

2. I looked into the `sort` command, which, as I discovered, outputs the entire contents of a file to the terminal, sorted alphabetically.

3. Next, I looked up the `uniq` command; my research showed that it removes adjacent duplicate lines, leaving only one copy of each consecutive block.

I ran the following command:

```bash
sort data.txt | uniq -u
```

- In the end, it returned the password I was looking for.

`sort data.txt`: I used this to sort the jumble of nonsensical lines alphabetically, grouping together those that begin with the same letter.

`uniq -u`: I used this to filter for only those lines that do not repeat, thanks to the `-u` flag.

## Conclusion

- In short, I learned how to use the `uniq` command to filter for the specific information I needed. To be honest, I previously had no idea how to use this command—especially the `-u` flag—or the various combinations possible with `uniq`.