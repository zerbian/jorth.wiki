# Syntax
## General
### Number Literals
```
1 -40 650
```
Integer numbers are getting pushed onto the stack.
## Arithmetic
All operations are in postfix notation and they consume their operands (pop from stack)
### Add
```
1 5 + print
```
```
6
```
### Subtract
```
5 1 - print
```
```
4
```
### Multiply
```
5 7 * print
```
```
35
```
### Modulo Devision
```
7 3 mod print
```
```
1
```
## Boolean
### Equals
```
3 1 == print
```
```
0
```
returns `0` for false and `1` for true.
### Less Than
```
10 3 < print
```
```
0
```
## Stack Manipulation
### Drop
```
10 11 drop print
```
```
10
```
Pops from the stack and drops it.
### Dup
```
3 dup print print
```
```
3 3
```
Dublicates top element of the stack.
### Swap
```
1 7 swap print print
```
```
7 1
```
Swaps the top two elements of the stack.
### Over
```
1 7 over print print print
```
```
1 7 1
```
Pushes and copies the second stack element to the stack.
## Output
Use `print` two print the top element of the stack. `print` pops the element.
## Conditional Logic
### If-Statement
```
10 10 == if
    1 print
else
    2 print
end
```
```
1
```

`if` pops the first element of the stack and checks it if its a `0` or a `1` and either executes block inside `if` and `end` or skips to `end`.

### While Loop
```
1 while dup 4 < do
    dup print
    1 +
end
```
```
3
2
1
```

## Import Files
```
include std.jorth
dupdup print print
```