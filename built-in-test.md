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
| -a | Returns true if file exists. Does the same thing as -e. |
| GitHub | [plugins/github/README.md][PlGh] |
| Google Drive | [plugins/googledrive/README.md][PlGd] |
| OneDrive | [plugins/onedrive/README.md][PlOd] |
| Medium | [plugins/medium/README.md][PlMe] |
| Google Analytics | [plugins/googleanalytics/README.md][PlGa] |