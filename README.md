# Command-Line Interpreter (Java)

A Unix-style **shell / command-line interpreter** written in Java. It supports common file-system commands, **pipes** (`|`) and **output redirection** (`>`, `>>`), and comes with a JUnit 5 test suite.

## Supported Commands

| Command | Description |
|---|---|
| `pwd` | Print the working directory |
| `cd <dir>` | Change directory (supports `..`) |
| `ls [-a] [-r]` | List directory contents. `-a` shows hidden files, `-r` lists recursively |
| `mkdir <dir>` | Create a directory |
| `rmdir <dir>` | Remove an empty directory |
| `touch <file>` | Create a file |
| `rm [-r] <target>` | Remove a file, or a directory recursively with `-r` |
| `mv <src> <dest>` | Move or rename a file or directory |
| `cat <file>` | Print file contents |
| `help` | List available commands |
| `exit` | Quit the shell |

### Operators

| Operator | Example | Behavior |
|---|---|---|
| `\|` | `ls \| cat` | Pipe one command's output into another |
| `>` | `ls > files.txt` | Write output to a file (overwrite) |
| `>>` | `ls >> files.txt` | Append output to a file |

## Example Session

```
Welcome to CLI! Type 'help' for a list of commands.
> mkdir demo
Directory created: demo
> touch demo/a.txt
File created: demo/a.txt
> ls -r
demo
a.txt
> ls > files.txt
> cat files.txt
demo
files.txt
> exit
```

## Design

- A single `processCommand` dispatcher parses input and routes each command to its own method.
- Pipes and redirection are handled before dispatch, so every command works with them.
- Input is validated with clear error messages for missing arguments, missing files, non-empty directories and so on.

## Run It

```bash
javac -d out src/CommandLineInterpreter.java
java -cp out CommandLineInterpreter
```

## Tests

`test/CommandLineInterpreterTest.java` has **17 JUnit 5 tests**. They cover every command, error cases (invalid `cd`, removing a missing file, `rm` on a directory without `-r`), redirection, append and pipes. Run them from your IDE, or with the JUnit Platform Console Launcher.
