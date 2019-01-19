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

<img src="https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/img/shell_flow.png" width="454" alt="shell flow chart">

## Functions

`void readInstruction(const char\* const filePath);`

This function reads instructions from a file. If you insert path of standard input(/dev/fd/0), the shell operates as an interactive mode.

It reads each instruction in the file, and call `parseAndExecute()`. An argument of function call is an instruction.

`void parseAndExecute(char* const instruction, int* const numOfChildProcs);`

This function executes instruction and return the number of children processes via the second argument. It executes all of programs in one instruction simultaneously.
