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
| -w | Returns true if the user running test has write permission to file. |
| -x | Returns true if file is executable by the user running test. |
| -z | Returns true if string string is empty, i.e. "". |
| string1 = string2 | Returns true if string1 and string2 are equal. |
| string1 != string2 | Returns true if string1 and string2 are not equal. |
| ! expr | Returns true if and only if the expression expr is null. |
| arg1 -eq arg2 | true if argument arg1 equals arg2. |
| arg1 -ne arg2 | true if argument arg1 is not equal to arg2. |
| arg1 -lt arg2 | true if numeric value arg1 is less than arg2. |
| arg1 -le arg2 | true if numeric value arg1 is less than or equal to arg2. |
| arg1 -ge arg2 | true if numeric value arg1 is greater than or equal to arg2 |