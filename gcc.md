### Adventure 

> Get started with gnu compiler collection. (gcc)

### gcc

gcc is the gnu compiler collection.

#### gcc on Windows

To use gcc on Windows, we need to setup our environment. gcc for Windows is available via a couple of options. 
 
* via [Cygwin](http://sourceware.org/cygwin/)
* via [MinGW](http://www.mingw.org/)

#### Using gcc on Cygwin

* Download & Install Cygwin
* Run `gcc`

```sh
$ gcc
-bash: gcc: command not found
```

You might be greeted with a command not found and may curse the system. Well seeking help on Google,

> http://stackoverflow.com/questions/25705726/bash-gcc-command-not-found-using-cygwin-when-compiling-c

We need to run the installer again and add the gcc on `Devel` category.

Re-running the command yields another error, but that's fine. gcc exists. :+1: 

```sh
$ gcc
gcc: fatal error: no input files
compilation terminated.
```

Let us type up a simple C program.  

```c
#include <stdio.h>

int main(){
 printf("Hello World!");
 return 0;
}
```

Program does nothing much. Just writes a `Hello World!` to the screen. No big deal. We can write better programs later. That's not the purpose we are here for.

Let's go ahead and compile the program.

```sh
$ gcc hello.c
```

No errors? Good. 

The output of the gcc compilation process is a `a.exe`. 

Okay!

Can we run this executable at the Cygwin prompt?

```sh
$ a
-bash: a: command not found
```

Well? Does not the file exist?

```
$ ls
a.exe  hello.c
```

What?? Creepy! What's going on?

Okay can we just run it from outside Cygwin, maybe from a command prompt(cmd.exe)?

We get a nasty `Missing cygwin1.dll` error. What the **?

Okay! Enough despair. Another Google search yields yet another help from Stackoverflow.

> http://stackoverflow.com/questions/6752578/the-program-cant-start-because-cygwin1-dll-is-missing-in-eclipse-cdt

`cygwin1.dll` apparently is a dependency. It lies in the `bin` directory of the Cygwin installation directory.

A modification to the `PATH` environment variable is needed to load this dll.

```sh
c:\cygwin64\usr\c>a
Hello World!
```

#### Observations 

* Observation #1

The gcc compiler can be used on Windows. We need to install Cygwin & add the gcc Devel package to run gcc.

* Observation #2

The gcc compiler produces a Windows compatible .exe, when run on top of Cygwin.

* Observation #3

Cygwin cannot run Windows binaries!

* Observation #4

The executable thus produced need cygwin.dll as a dependency to run. This is a dynamic/run time dependency. If found in the PATH, the program will execute.



