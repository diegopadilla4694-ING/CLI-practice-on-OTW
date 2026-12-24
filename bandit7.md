# OverTheWire Bandit - Level 7

## Objective
Locate the password in a file named `data.txt`; the password is positioned next to the word "millionth."

## Problem Resolution

1. To be honest, this level was very easy—it was just a matter of searching for a specific word. I was able to solve it using a single command:

```bash
grep -i "millionth" data.txt
```

`grep -i`: This command searches for the word "millionth," and the `-i` flag makes the search case-insensitive (ignoring whether the word is in uppercase or lowercase). This allowed me to find the word, with the password located right next to it.

## Conclusion

- In conclusion, it is clear that I need to continue learning how to use `grep` and its various flags. This command is far more powerful than it initially appears. I also took the time to research the command itself, as it includes many useful flags that will be valuable for my training in the field of cybersecurity.