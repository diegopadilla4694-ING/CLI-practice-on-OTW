# OverTheWire Bandit - Level 9

## Objective

Find the password within a file named `data.txt`. The file is a binary containing unusual characters; the password is preceded by several `=` signs and is one of the few readable strings within the text.

## Solving the Problem

1. This challenge was a bit tricky, as `data.txt` was a binary file that couldn't be executed or read in a standard way.

2. I initially tried the `base64 data.txt` command, but it wasn't very helpful; it just decoded the binary data into nonsensical output, and the `=` character only appeared once at the very end.

```bash
cat data.txt | strings | grep '='
```
- Ultimately, I ran this command:

`cat data.txt`: Used to access the file's contents.
`strings`: The most useful part—this command extracts readable text from within the binary data.
`grep '='`: Used to filter the output, showing ONLY the lines that contain an `=` sign, which helps in locating the password.

```bash
bandit9@bandit:~$ cat data.txt | strings | grep '='
`=Sc
}7;========== the
-c=,
=9lj
========== password
DO(%qy=
========== is
S=/D
=media|
0=6%J3^7
ab={
B=e"
Fy=W
========== "->The password was here on this line<-"
8{=9
9"=>-"
J='h
bandit9@bandit:~$
```

## Conclusions
- It is now clear to me that binary files can be processed using `base64`. While I hadn't used it before, I also learned that `base64` decoding isn't the right approach for extracting the few readable lines of text hidden within such files.