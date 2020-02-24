The** alias** utility shall create or redefine alias definitions or write the values of existing alias definitions to standard output.

### Syntax

```
alias [alias-name[=string]...]
```

```
unalias alias-name...

```

### Operands
|        |        |
| ------ | ------ |
| alias-name | Write the alias definition to standard output. |
| alias-name=string | Assign the value of string to the alias alias-name. |
|  | If no operands are given, all alias definitions shall be written to standard output. |

The **unalias** utility shall remove the definition for each alias name specified. 

### Syntax

```
unalias alias-name...

```

### Operands
|        |        |
| ------ | ------ |
| alias-name | The name of an alias to be removed. |