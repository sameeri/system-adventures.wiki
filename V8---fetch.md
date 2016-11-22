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