# OverTheWire Bandit - Level 11

## Objective

The objective of this level is to find the password inside a file named `data.txt`, which is encrypted using ROT13.

## What is ROT13?

ROT13 (a variation of the Caesar cipher) is a substitution cipher that shifts each letter 13 positions within the 26-letter Latin alphabet (A–Z). It works the same way for both encryption and decryption.

![alt text](img/image.png)

## Solving the Problem

This problem was a bit more complex, as I had never decrypted a Caesar cipher before. The Bandit instructions mentioned that the letters (A–Z, a–z) were shifted by 13 positions, which gave me the idea to use the `tr` command—though I wasn't initially sure how to perform the shift.

## Command

```bash
cat data.txt | tr 'a-zA-Z' 'n-za-mN-ZA-M'
```

1. First, I used `cat data.txt` to display the file's contents, which were unreadable. Also, note that `tr` cannot be used on its own; it must be used with pipes (`|`) or input redirection (`<`).

```bash
cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
```

2. I initially tried using `tr` with `a-z` and `A-Z`, but that didn't help much.

3. I did some research on how to use the command and eventually settled on this specific combination. 

```bash
tr 'a-zA-Z' 'n-za-mN-ZA-M'
```

- What does `tr` do here? First, it instructs Unix to take the letters of the alphabet (`a-zA-Z`)— both lowercase and uppercase—while excluding numbers and special characters.

- `'n-za-mN-ZA-M'` — this is the most interesting part, as this command segment instructs UNIX to perform a rotation. It takes the range `a-z` and splits it: `n-z` becomes the first part of the "rotated" alphabet, and `a-m` becomes the second. The same logic applies to uppercase letters (`A-Z`): the range is split into `N-Z` (the first part) and `A-M` (the second part).


## Lowercase (a–z)

```text
a b c d e f g h i j k l m n o p q r s t u v w x y z
```

## Uppercase (A–Z)

```text
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
```

## ROT13 Transformation

### Lowercase

```text
- `n o p q r s t u v w x y z` ↔ `a b c d e f g h i j k l m`
```

### Uppercase

```text
- `N O P Q R S T U V W X Y Z` ↔ `A B C D E F G H I J K L M`
```

## Conclusions
- First of all, it has become very clear to me that understanding the ROT13 cipher is important. To be honest, while I had previously seen how it works in Python, it never occurred to me that it was also possible to encrypt files in Linux—even using such simple ciphers.
- With the command snippet `tr 'a-zA-Z' 'n-za-mN-ZA-M'`, it became very clear to me how `tr` works and the combinations that can be created with it—for instance, using `'n-za-mN-ZA-M'` to map character ranges from 'n' to 'z' and 'a' to 'm'.