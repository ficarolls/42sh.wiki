cd - change the working directory

### Syntax

```
cd [-L] [-P] directory
```
```
cd [-]
```
### Options
|        |        |
| ------ | ------ |
| -L | Handle the operand dot-dot logically; symbolic link components shall not be resolved before dot-dot components are processed |
| -P | Handle the operand dot-dot physically; symbolic link components shall be resolved before dot-dot components are processed" |
| - | When a <hyphen-minus> is used as the operand, this shall be equivalent to the command: **cd "$OLDPWD" && pwd** which changes to the previous working directory and then writes its name. |