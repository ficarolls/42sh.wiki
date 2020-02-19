echo display a line of text

### Syntax

```
echo [-e] [-E] [-n] args
```

### Options
|        |        |
| ------ | ------ |
| -e | Enable interpretation of backslash escapes |
| -E | Disable interpretation of backslash escapes (default) |
| -n | Do not output the trailing newline |

If -e is in effect, the following sequences are recognized

|        |        |
| ------ | ------ |
| \0NNN | the character whose ASCII code is NNN (octal) |
| \\ | backslash |
| \a | alert (BEL) |
| \b | backspace |
| \c | suppress trailing newline |
| \f | form feed |
| \n | new line |
| \r | carriage return |
| \t | horizontal tab |
| \v | vertical tab |
| \xNN | the character whose ASCII code is NN (hex) |