 built-in test provides no output, but **returns** an exit status of **0** for "true" (test successful) and **1** for "false" (test failed).

[![N|Solid](https://cs8.pikabu.ru/post_img/2016/02/04/7/145458292112119207.jpg)](https://www.opennet.ru/man.shtml?topic=test&category=1&russian=0)
### Syntax

```
test [-b] [-c] [-d] [-e] [-f] [-g] [-L] [-p] [-r] [-s] [-S] [-u] [-w] [-x] file
```

```
test [-z] string
```

```
test string1 {= | != } string2
```

```
test arg1 {-eq | -ne | -lt | -le | -ge} arg2
```

```
test [!] expr
```

### Options
|        |        |
| ------ | ------ |
| -b | Returns true if file is "block-special". |
| -c | Returns true if file is "character-special." |
| -d | Returns true if file is a directory. |
| -e | Returns true if file exists. |
| -f | Returns true if file exists, and is a regular file. |
| -g | Returns true if file has the setgid bit set. |
| -L | Returns true if file is a symbolic link. |
| -p | Returns true if the file is a named pipe. |
| -r | Returns true if file is readable by the user running test. |
| -s | Returns true if file exists, and is not empty. |
| -S | Returns true if file is a socket. |
| -u | Returns true if file has the setuid bit set. |