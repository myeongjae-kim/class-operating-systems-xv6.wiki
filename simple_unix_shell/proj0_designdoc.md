# 0. Simple Unix Shell: Design Document

## Pseudo Code

```
If argc is 1, interactive mode, else batch mode.

Both interactive and batch mode are using same function.
The difference is that when interactive mode "prompt> " is printed
but batch mode, an instruction is printed.

First, parse input string to statements.
Next, parse statments to a program path and options.
Make a child process and execute the program.

The shell will run children processes simultaneously and wait all of them.

When the shell meets "quit", it terminates.
```

## Flow Chart

<img src="https://github.com/hrzon/Class_OperatingSystems_xv6/blob/master/img/shell_flow.png" width="454" alt="shell flow chart">

## Functions

쓰인 함수들. 뭐하는 애들인지 설명해라