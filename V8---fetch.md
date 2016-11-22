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

https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md


```sh
C:\sameeri\adventures>set DEPOT_TOOLS_WIN_TOOLCHAIN=0
```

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

http://stackoverflow.com/questions/35031964/build-chromium-in-visual-studio-2015

```sh
C:\sameeri\adventures>set GYP_MSVS_VERSION=2015
```

