### Adventure

> Check dependencies for the hello.exe 

#### Dependency Walker

A neat tool for viewing application dependencies is `depends.exe`.

We can download this tool from http://www.dependencywalker.com/

It does not have an installer. Just unzip the tool directory and run the exe.

You can load an exe file and depends will show you all the dependencies.

For our hello.exe,

the dependencies are 

* CYGWIN1.dll
* KERNEL32.dll

Awesome.

Now, we can in turn look at a dependency's dependencies. 

For instance, the Cygwin1.dll depends on Kernel32.dll. And Kernel32.dll depends on Ntdll.dll

You can read more about depends at https://msdn.microsoft.com/en-us/library/ms235265.aspx

