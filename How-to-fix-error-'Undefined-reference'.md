# How to fix error 'Undefined reference'

Readers who managed to work their way through chapter 1, may get stuck on chapter 2, with the compiler giving this error:
```
htpataic/main.c:17: undefined reference to `parseAndExecute'
```
"Undefined reference" is a common error in C programs that consist of two or more modules
(in the case of chapter 2, `main.c` and `parsexec.c`).
This is often caused by an incomplete build command:
`main.c` was included in the link phase, `parsexec.c` was not, hence the error.

People coming from 'modern' programming languages have become used to
a compiler that automatically follows up on 'import' hints or scrapes the entire project folder.
Classic C compilers are simple by design: they demand every necessary source file to be mentioned in the build command.
This may seem tiresome, but it's not.

Every chapter's source folder comes with a file named `makefile`.
This is basically a build script that ensures all necessary source files are included.
It was designed to work in [GNU/Linux](https://en.wikipedia.org/wiki/Linux),
but [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) users may benefit from it too.

## GNU/Linux, command line

This is the recommended way of working, especially in later chapters, where additional GNU tooling is used.
Being a Windows users is hardly an excuse; install [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux).

- Command to build: `make`
- Command to run: `./lilcave`
- Command to build and if successful, run: `make && ./lilcave`

## Windows, Visual Studio Code with MinGW

I assume you followed [these instructions](https://code.visualstudio.com/docs/cpp/config-mingw).
An excellent walkthrough, but unfortunately, it says little about working with multiple modules,
apart from this brief explanation in section
[Modifying tasks.json](https://code.visualstudio.com/docs/cpp/config-mingw#_modifying-tasksjson):

> To build multiple C++ files in your `tasks.json`,
> you must explicitly list the files,
> use a build system like `make` or `cmake`
> or implement the following workarounds: https://www.msys2.org/docs/c/#expanding-wildcard-arguments.

Let's try the first two suggestions.

### 1. Explicitly list the files.

File `tasks.json` will automatically appear in VSCode's file explorer the first time you tried to build.
Open the file and find this line:
```
"${file}",
```
Below that line, add a new line:
```
"${fileDirname}\\parsexec.c",
```
Note: more files need to be added here in later chapters.

Now open `main.c` and select 'Run C/C++ file' from the buttons above the editor.

### 2. Makefile

In VSCode's file explorer, click file `makefile`.
VSCode will immediately propose a new extension (if not already installed):

> Do you want to install the recommended 'Makefile Tools' extension from Microsoft for the Makefile language?

Just click the install button and you will find a new option 'makefile' in VSCode's activity bar.
Click it and you will see a list of configuration options.
At the very least, set these:
- Configuration: Default
- Build target: lilcave
- Launch target: lilcave
- Make: mingw32-make.exe

Now you can use the buttons at the top of the 'makefile' panel to build and run the program.

## Windows, command line

Here's an example of calling GCC from PowerShell (assuming `gcc.exe` is in the path):
```
gcc main.c parsexec.c
```
The number of modules increases from chapter to chapter, so wildcards may be more convenient:
```
gcc (gi *.c)
```
