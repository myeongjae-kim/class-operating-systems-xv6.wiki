# 0. Simple Unix Shell: Specification

Below specification is from <a href="https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/reqs/project01_simple_unix_shell.pdf">this</a> document.

- This project is for the Linux, not xv6.
- In this programming assignment, you will implement a simple user-level command line interpreter. (also called shell)
- Basically, shell operates in this way : when user types command to the prompt, shell creates a child process and execute the command.

```
$ ./shell

prompt> ls -al
(output of “ls –al” is shown here ...)
prompt>
```

- Shell can be run in two ways : **Interactive mode & Batch mode**
- In interactive mode, shell displays a prompt and user types in a command atthe prompt. (see above example)
- Each line may contain multiple commands separated with the ; character.
- Each command separated by ; character should be run simultaneously. It means that multiple processes run their command concurrently and parent process should wait all children before printing the next prompt. (As result, the output of this batched commands can be shown intermixed)
  - (ex) It is a valid command : **prompt> ls –al ; cat file ; pwd**
- In batch mode, shell is started by specifying a batch file on its command line.The batch file contains the list of commands that should be executed.
- In batch mode, you don’t need to display a prompt, but should echo each line you read from the batch file back to the user before executing it.
- In both interactive and batch mode, shell stops accepting new commandswhen it sees the **quit** command or reaches the end of the input stream (i.e.,the end of file or user types **Ctrl+D**)

## Example (Interactive Mode)

```
$ ./shell
prompt>
prompt> ls
  (ls output is shown ...)
prompt> ls –al ; cat file
  (outputs of two commands can be shown intermixed)
prompt> quit
$

```

## Example (Batch Mode)

```
$ vi [batchfile]

ls
/bin/ls -al
ls ; pwd ; cat file

```

```
$ ./shell [batchfile]

ls
  (output of “ls”)
/bin/ls –al
  (output of “/bin/ls –al”)
ls ; pwd ; cat file
  (outputs of “ls”, “pwd”, “cat file”. this can be shown intermixed)
$
```

## Useful Hints

- You should be familiar with **fork()**, **execvp()**, and **wait()/waitpid()** system call to implement this project. See the man page.
  - In **execvp()**, the list of arguments must be terminated with a NULL pointer;
- When reading/parsing the command from input string, you may want to look at **fgets(), strtok()** function.
