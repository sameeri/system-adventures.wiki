Okay! 

We are on a mission here. Its the road to glory. 

Let us go ahead and build V8.

The build process is described in the project's wiki on Github. 

https://github.com/v8/v8/wiki

Since it does not look very easy, (looking from the docs, that is) we shall record each step so that we may refer to the process sometime later, if need be.

Before anything else, I have to describe my platform.

I have the following currently installed.

* Windows 7
* Microsoft Visual Studio 2015, community edition
* VC++ is installed as well.
* Cygwin with gcc and Make


Lets jump to the Building part of the docs.

> Do not just git clone the git Urls provided.

That's the first warning.

> Install depot_tools, instead.

http://dev.chromium.org/developers/how-tos/install-depot-tools

I followed the Windows version of this, 
* first downloading and unzipping it
* And adding the location of depot_tools to the PATH

> Make sure you have depot_tools accessible.

* This can be done by running the `gclient` command.

```sh
C:\sameeri\adventures>gclient
```

> Fetch source code

* This can be done by running the `fetch` command.

```sh
C:\sameeri\adventures>fetch v8
Running: 'C:\sameeri\open\depot_tools\python276_bin\python.exe' 'C:\sameeri\open
\depot_tools\gclient.py' root
Running: 'C:\sameeri\open\depot_tools\python276_bin\python.exe' 'C:\sameeri\open
\depot_tools\gclient.py' config --spec 'solutions = [
  {
    "url": "https://chromium.googlesource.com/v8/v8.git",
    "managed": False,
    "name": "v8",
    "deps_file": "DEPS",
    "custom_deps": {},
  },
]
'
Running: 'C:\sameeri\open\depot_tools\python276_bin\python.exe' 'C:\sameeri\open
\depot_tools\gclient.py' sync --with_branch_heads
Error: Command 'C:\\sameeri\\open\\depot_tools\\python276_bin\\python.exe v8/gyp
files/landmines.py' returned non-zero exit status 1 in C:\sameeri\adventures
Traceback (most recent call last):
  File "C:\sameeri\open\depot_tools\\fetch.py", line 300, in <module>
    sys.exit(main())
  File "C:\sameeri\open\depot_tools\\fetch.py", line 295, in main
    return run(options, spec, root)
  File "C:\sameeri\open\depot_tools\\fetch.py", line 289, in run
    return checkout.init()
  File "C:\sameeri\open\depot_tools\\fetch.py", line 132, in init
    self.run_gclient(*sync_cmd)
  File "C:\sameeri\open\depot_tools\\fetch.py", line 76, in run_gclient
    return self.run(cmd_prefix + cmd, **kwargs)
  File "C:\sameeri\open\depot_tools\\fetch.py", line 66, in run
    return subprocess.check_output(cmd, **kwargs)
  File "C:\sameeri\open\depot_tools\python276_bin\lib\subprocess.py", line 573,
in check_output
    raise CalledProcessError(retcode, cmd, output=output)
subprocess.CalledProcessError: Command '('C:\\sameeri\\open\\depot_tools\\python
276_bin\\python.exe', 'C:\\sameeri\\open\\depot_tools\\gclient.py', 'sync', '--w
ith_branch_heads')' returned non-zero exit status 2
```

Oh no! There goes our first error.

The best way to tackle errors is to search Google.

I have found these two references which are really important.

There are more things to be done apparently.

https://bugs.chromium.org/p/chromium/issues/detail?id=230691

https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md

> Set the `DEPOT_TOOLS_WIN_TOOLCHAIN` environment variable 

```sh
C:\sameeri\adventures>set DEPOT_TOOLS_WIN_TOOLCHAIN=0
```

> Retry getting sources 

* This can be done by running `gclient sync` command.

```sh
C:\sameeri\adventures>gclient sync
Syncing projects: 100% (22/22), done.

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/gypfil
es/landmines.py' in 'C:\sameeri\adventures'
Traceback (most recent call last):
  File "v8/gypfiles/landmines.py", line 245, in <module>
    sys.exit(main())
  File "v8/gypfiles/landmines.py", line 232, in main
    gyp_environment.set_environment()
  File "C:\sameeri\adventures\v8\gypfiles\gyp_environment.py", line 60, in set_e
nvironment
    vs_toolchain.SetEnvironmentAndGetRuntimeDllDirs()
  File "C:\sameeri\adventures\v8\gypfiles\vs_toolchain.py", line 76, in SetEnvir
onmentAndGetRuntimeDllDirs
    os.environ['GYP_MSVS_OVERRIDE_PATH'] = DetectVisualStudioPath()
  File "C:\sameeri\adventures\v8\gypfiles\vs_toolchain.py", line 142, in DetectV
isualStudioPath
    ' not found.') % (version_as_year))
Exception: Visual Studio Version 2013 (from GYP_MSVS_VERSION) not found.
Error: Command 'C:\\sameeri\\open\\depot_tools\\python276_bin\\python.exe v8/gyp
files/landmines.py' returned non-zero exit status 1 in C:\sameeri\adventures
```

Crap. More errors.

Another search for "Build V8 in Visual Studio 2015" yielded:

http://stackoverflow.com/questions/35031964/build-chromium-in-visual-studio-2015

> Set the `GYP_MSVS_VERSION` environment variable

```sh
C:\sameeri\adventures>set GYP_MSVS_VERSION=2015
```

> Retry getting sources

```sh
C:\sameeri\adventures>gclient sync
Syncing projects: 100% (22/22), done.

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/gypfil
es/landmines.py' in 'C:\sameeri\adventures'
Clobbering due to missing landmines file.

________ running 'download_from_google_storage --no_resume --platform=win32 --no
_auth --bucket chromium-clang-format -s v8/buildtools/win/clang-format.exe.sha1'
 in 'C:\sameeri\adventures'
0> Downloading v8/buildtools/win/clang-format.exe...
Success!
Downloading 1 files took 9.083000 second(s)

________ running 'download_from_google_storage --no_resume --platform=darwin --n
o_auth --bucket chromium-clang-format -s v8/buildtools/mac/clang-format.sha1' in
 'C:\sameeri\adventures'
The current platform doesn't match "darwin", skipping.

________ running 'download_from_google_storage --no_resume --platform=linux* --n
o_auth --bucket chromium-clang-format -s v8/buildtools/linux64/clang-format.sha1
' in 'C:\sameeri\adventures'
The current platform doesn't match "linux*", skipping.

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/tools/
gcmole/download_gcmole_tools.py' in 'C:\sameeri\adventures'
Skipping gcmole download as gcmole is not set in gyp flags.

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/tools/
jsfunfuzz/download_jsfunfuzz.py' in 'C:\sameeri\adventures'
Skipping jsfunfuzz download as jsfunfuzz is not set in gyp flags.

________ running 'download_from_google_storage --no_resume --platform=win32 --no
_auth --bucket chromium-luci -d v8/tools/luci-go/win64' in 'C:\sameeri\adventure
s'
0> Downloading v8/tools/luci-go/win64\isolate.exe...
Success!
Downloading 1 files took 11.138000 second(s)
Hook 'download_from_google_storage --no_resume --platform=win32 --no_auth --buck
et chromium-luci -d v8/tools/luci-go/win64' took 11.29 secs

________ running 'download_from_google_storage --no_resume --platform=darwin --n
o_auth --bucket chromium-luci -d v8/tools/luci-go/mac64' in 'C:\sameeri\adventur
es'
The current platform doesn't match "darwin", skipping.

________ running 'download_from_google_storage --no_resume --platform=linux* --n
o_auth --bucket chromium-luci -d v8/tools/luci-go/linux64' in 'C:\sameeri\advent
ures'
The current platform doesn't match "linux*", skipping.

________ running 'download_from_google_storage --no_resume --platform=win32 --no
_auth --bucket chromium-gn -s v8/buildtools/win/gn.exe.sha1' in 'C:\sameeri\adve
ntures'
0> Downloading v8/buildtools/win/gn.exe...
Success!
Downloading 1 files took 7.934000 second(s)

________ running 'download_from_google_storage --no_resume --platform=darwin --n
o_auth --bucket chromium-gn -s v8/buildtools/mac/gn.sha1' in 'C:\sameeri\adventu
res'
The current platform doesn't match "darwin", skipping.

________ running 'download_from_google_storage --no_resume --platform=linux* --n
o_auth --bucket chromium-gn -s v8/buildtools/linux64/gn.sha1' in 'C:\sameeri\adv
entures'
The current platform doesn't match "linux*", skipping.

________ running 'download_from_google_storage --no_resume --no_auth -u --bucket
 v8-wasm-fuzzer -s v8/test/fuzzer/wasm.tar.gz.sha1' in 'C:\sameeri\adventures'
0> Downloading v8/test/fuzzer/wasm.tar.gz...
0> Extracting 646 entries from v8/test/fuzzer/wasm.tar.gz to v8/test/fuzzer/wasm

Success!
Downloading 1 files took 12.529000 second(s)
Hook 'download_from_google_storage --no_resume --no_auth -u --bucket v8-wasm-fuz
zer -s v8/test/fuzzer/wasm.tar.gz.sha1' took 12.73 secs

________ running 'download_from_google_storage --no_resume --no_auth -u --bucket
 v8-wasm-asmjs-fuzzer -s v8/test/fuzzer/wasm_asmjs.tar.gz.sha1' in 'C:\sameeri\a
dventures'
0> Downloading v8/test/fuzzer/wasm_asmjs.tar.gz...
0> Extracting 172 entries from v8/test/fuzzer/wasm_asmjs.tar.gz to v8/test/fuzze
r/wasm_asmjs
Success!
Downloading 1 files took 8.454000 second(s)

________ running 'download_from_google_storage --no_resume --no_auth -u --bucket
 chromium-v8-closure-compiler -s v8/src/inspector/build/closure-compiler.tar.gz.
sha1' in 'C:\sameeri\adventures'
0> Downloading v8/src/inspector/build/closure-compiler.tar.gz...
0> Extracting 4 entries from v8/src/inspector/build/closure-compiler.tar.gz to v
8/src/inspector/build/closure-compiler
Success!
Downloading 1 files took 8.939000 second(s)

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/build/
linux/sysroot_scripts/install-sysroot.py --running-as-hook' in 'C:\sameeri\adven
tures'

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/third_
party/instrumented_libraries/scripts/download_binaries.py' in 'C:\sameeri\advent
ures'

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/gypfil
es/vs_toolchain.py update' in 'C:\sameeri\adventures'

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/third_
party/binutils/download.py' in 'C:\sameeri\adventures'

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/gypfil
es/download_gold_plugin.py' in 'C:\sameeri\adventures'
Gold plugin download not supported on windows.

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/tools/
clang/scripts/update.py --if-needed' in 'C:\sameeri\adventures'

________ running 'C:\sameeri\open\depot_tools\python276_bin\python.exe v8/gypfil
es/gyp_v8 --running-as-hook' in 'C:\sameeri\adventures'
GYP is now disabled by default in runhooks.

If you really want to run this, either run
`python gypfiles/gyp_v8` explicitly by hand
or set the environment variable GYP_CHROMIUM_NO_ACTION=0.
```

Awesome! Looks like it has done its job successfully.

```sh
C:\sameeri\adventures>cd v8
```

> Generate gyp files

https://github.com/v8/v8/wiki/Building%20with%20Gyp

Now we have sources, we can go ahead and build it. To do this we need to use `gyp files`.

gypfiles first need to be generated.

```sh
C:\sameeri\adventures\v8>python gypfiles/gyp_v8
Updating projects from gyp files...
```

Well, it finished but i didn't find any `sln` file in the build directory.

That was annoying!

Another google search.

http://stackoverflow.com/questions/38015585/cannot-generate-solution-file-of-v8-with-gyp-for-visual-studio-2013

> Set the `GYP_GENERATORS` environment variable

```sh
C:\sameeri\adventures\v8>set GYP_GENERATORS=msvs

> Regenerate the gyp files

C:\sameeri\adventures\v8>python gypfiles/gyp_v8
Updating projects from gyp files...
```

I could not find the sln files yet again.

So i looked into the `gypfiles` directory.

And both the sln files were there.

> Build from Visual Studio

I Opened up All.sln in Visual Studio and built the solution.

All kinds of errors.

I tried the same with all.sln.

I couldn't make sense of the errors. Looked like dependencies were failing and i had no clue why.

What the !

I tried using ninja.

```sh
$ ninja -C out/Debug d8
```

Other kinds of errors. 

This time it had a `stddef.h` not found.

I assumed that it was a problem with Windows SDK.

Windows 8.1 SDK, and Python on Cygwin are the only things that i did not have. I had Windows 10 SDK but maybe it doesn't use that. But anyways, i went back to the `msvs` option of generating gyp files.

The All.sln file was ready.

And i built it. 

I was crossing my fingers.

Oh my God!! IT built it. Thank God. 

That is fantastic.

I can only trace it back to the Windows 8.1 SDK and Python on Cygwin as the missing dependencies.

I would love to do this from scratch when i have enough time to list the dependencies correctly.

For the purpose of this adventure we have built V8 successfully.