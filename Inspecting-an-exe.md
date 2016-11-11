### Adventure

> Inspect the contents of an exe file.

Okay! We have written a `c` program. We have compiled it successfully. We even understood what happens when the compiler runs.

We have a `.exe` as the output file.

Now what is this file? How can we see it? Can we open it with a text editor? Can we make sense of stuff?

Well, try it out. It's gibble-de-doo when you open it up with a text editor.

Since it is a binary.

We would need a special tool to read it's contents.

There is a special tool called the `dumpbin` that we can obtain with the Visual Studio tools.

Since i have Visual Studio 2015 community edition installed on my machine, let me go ahead and show what it's like.

#### Running dumpbin

Running dumpbin by itself, without any options gives us the options that can be passed along.

```sh
C:\> C:\cygwin64\usr\c>dumpbin
Microsoft (R) COFF/PE Dumper Version 14.00.23026.0
Copyright (C) Microsoft Corporation.  All rights reserved.

usage: DUMPBIN [options] [files]

   options:

      /ALL
      /ARCHIVEMEMBERS
      /CLRHEADER
      /DEPENDENTS
      /DIRECTIVES
      /DISASM[:{BYTES|NOBYTES}]
      /ERRORREPORT:{NONE|PROMPT|QUEUE|SEND}
      /EXPORTS
      /FPO
      /HEADERS
      /IMPORTS[:filename]
      /LINENUMBERS
      /LINKERMEMBER[:{1|2}]
      /LOADCONFIG
      /NOLOGO
      /OUT:filename
      /PDATA
      /PDBPATH[:VERBOSE]
      /RANGE:vaMin[,vaMax]
      /RAWDATA[:{NONE|1|2|4|8}[,#]]
      /RELOCATIONS
      /SECTION:name
      /SUMMARY
      /SYMBOLS
      /TLS
      /UNWINDINFO
```

Awesome. So when we pass a binary file as an input to this tool, it dumps the summary.

```sh
C:\cygwin64\usr\c>dumpbin hello.exe
Microsoft (R) COFF/PE Dumper Version 14.00.23026.0
Copyright (C) Microsoft Corporation.  All rights reserved.


Dump of file hello.exe

File Type: EXECUTABLE IMAGE

  Summary

        1000 .bss
        1000 .buildid
        1000 .data
        1000 .debug_abbrev
        1000 .debug_aranges
        1000 .debug_frame
        7000 .debug_info
        1000 .debug_line
        1000 .debug_loc
        1000 .debug_ranges
        1000 .debug_str
        1000 .idata
        1000 .pdata
        1000 .rdata
        1000 .rsrc
        1000 .text
        1000 .xdata
```

> Notice that the header of the tool reads : COFF/PE Dumper 

If we run the `/all` switch, then a lot of numbers might just run on the screen and you might be reminded of Matrix. :p

Anyway, we can pipe the output of this command to `more` and read some text at a time.

Doing so,

```sh
Microsoft (R) COFF/PE Dumper Version 14.00.23026.0
Copyright (C) Microsoft Corporation.  All rights reserved.


Dump of file hello.exe

PE signature found

File Type: EXECUTABLE IMAGE

FILE HEADER VALUES
            8664 machine (x64)
              11 number of sections
        58264E56 time date stamp Fri Nov 11 17:03:50 2016
            BC00 file pointer to symbol table
             29F number of symbols
              F0 size of optional header
              27 characteristics
                   Relocations stripped
                   Executable
                   Line numbers stripped
                   Application can handle large (>2GB) addresses

OPTIONAL HEADER VALUES
             20B magic # (PE32+)
            2.25 linker version
             800 size of code
            1E00 size of initialized data
             200 size of uninitialized data
            1000 entry point (0000000100401000)
            1000 base of code
       100400000 image base (0000000100400000 to 0000000100417FFF)
            1000 section alignment
             200 file alignment
            4.00 operating system version
            0.00 image version
            5.02 subsystem version
               0 Win32 version
           18000 size of image
             600 size of headers
           1F4B9 checksum
               3 subsystem (Windows CUI)
            8000 DLL characteristics
                   Terminal Server Aware
          200000 size of stack reserve
            1000 size of stack commit
          100000 size of heap reserve
            1000 size of heap commit
               0 loader flags
              10 number of directories
               0 [       0] RVA [size] of Export Directory
            8000 [     2C8] RVA [size] of Import Directory
            9000 [     4E8] RVA [size] of Resource Directory
            5000 [      D8] RVA [size] of Exception Directory
               0 [       0] RVA [size] of Certificates Directory
               0 [       0] RVA [size] of Base Relocation Directory
```

And we can keep reading.

#### coff and pe

dumpbin can understand two types of file formats. The `COFF`, 'PE', and the `PE+` (64 bit) formats.

These files are the binary formats for exectuables on the Unix-based and the Windows Operating systems.

These file formats are open specifications so that language providers can build tools to correctly generate the types of files the OS expects.

##### References:

Always good to look at:

https://en.wikipedia.org/wiki/COFF

https://en.wikipedia.org/wiki/Portable_Executable

https://en.wikipedia.org/wiki/Comparison_of_executable_file_formats

http://www.osdever.net/documents/PECOFF.pdf
