Saibaba Vinayakaya Namaha! Saraswati devi
------- ------------------ --------------


```gclient
C:\sameeri\adventures>gclient
Installing python 2.7.6...
Fetching from https://storage.googleapis.com/chrome-infra/python276_bin.zip
Ensuring CIPD client is up-to-date
GET https://chrome-infra-packages.appspot.com/_ah/api/repo/v1/instance/resolve?v
ersion=bccdb9a605037e3dd2a8a64e79e08f691a6f159d&package_name=infra%2Ftools%2Fcip
d%2Fwindows-amd64
CIPD client bccdb9a605037e3dd2a8a64e79e08f691a6f159d => bccdb9a605037e3dd2a8a64e
79e08f691a6f159d
GET https://chrome-infra-packages.appspot.com/_ah/api/repo/v1/client?instance_id
=bccdb9a605037e3dd2a8a64e79e08f691a6f159d&package_name=infra%2Ftools%2Fcipd%2Fwi
ndows-amd64
CIPD client binary info:
{
  "client_binary":{
    "fetch_url":"https://storage.googleapis.com/chrome-infra-packages/store/SHA1
/80bf92a4279f18dcfd775f7d7b9b8857cbdc07ca?GoogleAccessId=446031626781-otmjovfqg0
9mmp9a1v7sbk1827e9k38f%40developer.gserviceaccount.com&Expires=1479779348&Signat
ure=pxEJaFYIx%2Bz%2FHj3O5cw0kgecs6IXTHLYDOlm6Ux9pReJAOPfDSTabnmn3n7U4%2FmH%2Fqb%
2Fil4%2FHQ1OW2MBUzKfyX46hFyrgtq%2BR%2BoRez0k4Oef0cj3DnbWV4y%2BLiPlMON1kfWZXhv9Va
sja%2Foo2q0B11vaKa150pH%2FMS9CwPE7N2w%3D",
    "file_name":"cipd.exe",
    "sha1":"80bf92a4279f18dcfd775f7d7b9b8857cbdc07ca",
    "size":"12682240"
  },
  "etag":"\"klmD7St9j1caKhEua58kkAgnm0A/g3noVm-ekr0jlsOPJL_KgsBNQhY\"",
  "instance":{
    "instance_id":"bccdb9a605037e3dd2a8a64e79e08f691a6f159d",
    "package_name":"infra/tools/cipd/windows-amd64",
    "registered_by":"user:446450136466-p1anmb0n337qhh7u5sfsrbaq95ieks9p@develope
r.gserviceaccount.com",
    "registered_ts":"1464368295653400"
  },
  "kind":"repo#resourcesItem",
  "status":"SUCCESS"
}
GET https://storage.googleapis.com/chrome-infra-packages/store/SHA1/80bf92a4279f
18dcfd775f7d7b9b8857cbdc07ca?GoogleAccessId=446031626781-otmjovfqg09mmp9a1v7sbk1
827e9k38f%40developer.gserviceaccount.com&Expires=1479779348&Signature=pxEJaFYIx
%2Bz%2FHj3O5cw0kgecs6IXTHLYDOlm6Ux9pReJAOPfDSTabnmn3n7U4%2FmH%2Fqb%2Fil4%2FHQ1OW
2MBUzKfyX46hFyrgtq%2BR%2BoRez0k4Oef0cj3DnbWV4y%2BLiPlMON1kfWZXhv9Vasja%2Foo2q0B1
1vaKa150pH%2FMS9CwPE7N2w%3D
Fetched CIPD client infra/tools/cipd/windows-amd64:bccdb9a605037e3dd2a8a64e79e08
f691a6f159d at C:\sameeri\open\depot_tools\cipd
[P9076 18:49:12.517 client.go:945 I] Packages to be installed:
[P9076 18:49:12.517 client.go:947 I]   infra/depot_tools/git_installer/windows-a
md64:aa854a934e4d7fb24cc10b5d8b6f105494e16362
[P9076 18:49:12.517 client.go:824 I] cipd: resolving fetch URL for infra/depot_t
ools/git_installer/windows-amd64:aa854a934e4d7fb24cc10b5d8b6f105494e16362
[P9076 18:49:12.673 storage.go:249 I] cipd: initiating the fetch
[P9076 18:49:13.172 storage.go:214 I] cipd: about to fetch 29.4 Mb
[P9076 18:49:13.172 storage.go:205 I] cipd: fetching - 0%
[P9076 18:49:17.648 storage.go:205 I] cipd: fetching - 100%
[P9076 18:49:17.648 storage.go:205 I] cipd: fetching - 100%
[P9076 18:49:17.648 storage.go:221 I] cipd: fetch finished successfully
[P9076 18:49:17.648 client.go:779 I] cipd: successfully fetched infra/depot_tool
s/git_installer/windows-amd64:aa854a934e4d7fb24cc10b5d8b6f105494e16362
[P9076 18:49:17.835 deployer.go:131 I] Deploying infra/depot_tools/git_installer
/windows-amd64:aa854a934e4d7fb24cc10b5d8b6f105494e16362 into c:\users\sameeri\ap
pdata\local\temp\tmpiwtgpy
[P9076 18:49:21.086 deployer.go:221 I] Successfully deployed infra/depot_tools/g
it_installer/windows-amd64:aa854a934e4d7fb24cc10b5d8b6f105494e16362
[P9076 18:49:21.102 client.go:1007 I] All changes applied.
Usage: gclient.py <command> [options]

Meta checkout dependency manager for Git.

Commands are:
  cleanup  dEPRECATED: SVN-only. Cleaned up all working copies
  config   creates a .gclient file in the current directory
  diff     displays local diff for every dependencies
  fetch    fetches upstream commits for all modules
  grep     greps through git repos managed by gclient
  help     prints list of commands or help for a specific command
  hookinfo outputs the hooks that would be run by `gclient runhooks`
  pack     generates a patch which can be applied at the root of the tree
  recurse  operates [command args ...] on all the dependencies
  revert   reverts all modifications in every dependencies
  revinfo  outputs revision info mapping for the client and its dependencies
  root     outputs the solution root (or current dir if there isn't one)
  runhooks runs hooks for files that have been modified in the local working cop
y
  status   shows modification status for every dependencies
  sync     checkout/update all modules
  verify   verifies the DEPS file deps are only from allowed_hosts

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -j JOBS, --jobs=JOBS  Specify how many SCM commands can run in parallel;
                        defaults to 8 on this machine
  -v, --verbose         Produces additional output for diagnostics. Can be
                        used up to three times for more logging info.
  --gclientfile=CONFIG_FILENAME
                        Specify an alternate .gclient file
  --spec=SPEC           create a gclient file containing the provided string.
                        Due to Cygwin/Python brokenness, it can't contain any
                        newlines.
  --no-nag-max          Ignored for backwards compatibility.

C:\sameeri\adventures>
```sg

