# OverTheWire Bandit - Level 10

## Objective

The goal here is to find the password in a file named `data.txt`. As in previous levels, the password is present, but this time it is encoded in Base64.

## Solving the Problem

1. First, I used the `cat data.txt` command to examine the file's contents; it didn't contain as much text as in some other levels.

```bash
bandit10@bandit:~$ cat data.txt
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
```

Clearly, it is not human-readable.

2. Next, I tried using the `base64` command.

```bash
bandit10@bandit:~$ base64 data.txt
VkdobElIQmhjM04zYjNKa0lHbHpJSEJaWms5Wk5raDNWWE5FYWpWeVREbFZkbmxvVlRkTlEyMTJP
SFpPTlZKdkNnPT0K
```

I realized that since `base64` encodes plain text into a format using 64 printable characters, applying the command to already-encoded text simply re-encodes it, making it even less readable.

## Final Solution

```bash
bandit10@bandit:~$ base64 -d data.txt
The password is "->The password was here on this line<-"
bandit10@bandit:~$
```

1. After doing some research, I discovered that the `base64` command—like most Linux commands—supports various flags. I used `base64 -d` (where `-d` stands for "decode"), which returned the original text containing the password I needed. 


## Conclusion
- In the end, I learned that an already encoded text can be encoded even further. I fell into the trap of assuming that simply using `base64` —even with the `-d` flag—would decode a piece of text that had undergone multiple layers of encoding, when in reality, that approach wouldn't work at all for retrieving the key I needed.