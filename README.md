# ShellC

[![build](https://github.com/MatiiiBL/ShellC/actions/workflows/build.yml/badge.svg)](https://github.com/MatiiiBL/ShellC/actions/workflows/build.yml)

A tiny Unix shell written in C. Think of it as a very, very small `bash`: it
runs programs (looking them up in `$PATH`), has `cd` and `exit` built in,
understands quotes, and tells you when a command fails. That's about it (see
[what it doesn't do](#what-it-doesnt-do)).

It's a learning project: I wanted to see what a shell actually does
underneath, from reading a line and splitting it into words to `fork`, `exec`,
`wait` and signals.

## What it can do

Here's a simple example of what it looks like:

```
$ echo hello world
hello world
$ /usr/bin/printf "The cat's name is %s.\n" 'Pepe Gonzalez'
The cat's name is Pepe Gonzalez.
$ cd /usr
$ pwd
/usr
$ false
error: command exited with code 1
$ nope
error: nope: command not found
error: command exited with code 127
$ echo "oops, I forgot to close this
error: mismatched quotes
$ exit
```

Everything the shell itself prints (the `$ ` prompt and the `error:` lines) goes
to *stderr*.

## What it doesn't do

- No pipes (`|`), redirections (`<`, `>`), `;`, `&&`, background jobs (`&`),
  variables (`$HOME`), wildcards (`*`) or backslash escapes. They're all passed
  to the program as plain text.
- Words are split on spaces only, so a tab doesn't separate them.
- `cd` needs exactly one directory (a plain `cd` doesn't take you home), and
  `exit` ignores its arguments and always exits with status 0.
- Ctrl-C isn't handled, so it ends the shell too, not just the running
  command. Ctrl-D on an empty line quits, like `exit`.

## Building and running

You need a C17 compiler (`clang` or `gcc`) and `make`. That's it: no extra
libraries, just plain C and the standard Unix system calls.

```sh
make          # builds build/shellc
make run      # builds it and starts the shell
make debug    # an extra-careful build in build/debug/shellc, with AddressSanitizer and UndefinedBehaviorSanitizer on
make clean    # deletes the build/ folder
make rebuild  # clean, then build
```

You can also feed it commands on stdin instead of typing them (that's the
shell's input coming from a pipe; the shell itself doesn't understand `|`):

```sh
printf 'echo hi\ncd /usr\npwd\n' | ./build/shellc
```

The CI ([`build.yml`](.github/workflows/build.yml)) builds it on Ubuntu with
both gcc and clang, fails if the compiler prints any warning, and builds the
sanitizer version too. There are no automated tests: CI only checks that it
builds.

## How it works

Every line goes through the same few steps:

```
read a line ──► split it into words ──► is it cd or exit? ──yes──► the shell does it itself
                                                │
                                                no
                                                ▼
                                    start the program, wait for it,
                                    and say so if it failed
```

The code is split up the same way, one file per step:

| File | Functionality |
|---|---|
| `src/main.c` | the main loop: show the prompt, then read → split → run |
| `src/input.c` | reads one line of input |
| `src/parser.c` | splits the line into words and deals with the quotes |
| `src/builtin.c` | the built-in commands, `cd` and `exit` |
| `src/exec.c` | starts programs and reports how they ended |

Each one except `main.c` has a matching header in `include/`.

## A few details

It reads the input one byte at a time. Sounds slow, but it's on purpose: the
programs the shell starts share its input, so if the shell grabbed everything
at once, it could take lines that were meant for the program.

For instance:

```sh
printf 'cat\nhello\n' | ./build/shellc
```

`cat` should get the `hello`, and it does, because the shell only ever takes its
own line.

There's no malloc anywhere. A line is at most 1000 characters (newline
included) with at most 100 arguments, so a couple of fixed-size arrays are more
than enough! A line that's too long gets an error instead of being cut off.

A failed command never becomes a second shell! If the program can't be
started, the child process prints the error and quits right away with
`_exit(127)`, so it never gets back to the shell's loop.

I had a bug where, if the shell's own output went to a pipe that nobody was
reading anymore (like `./build/shellc 2>&1 | head -1`), the system killed the
shell with the SIGPIPE signal. Now the shell catches that signal with a handler
that literally does nothing, so the write just fails and it moves on. (If I
just ignored the signal, every program the shell starts would inherit that and
ignore it too. A handler is reset when a program starts, so they're
unaffected.)

Finally: I used AI as a helper to learn concepts that were new to me, since
there were some parts of this project I didn't fully grasp before. However,
everything in this project was written and tested by myself!
