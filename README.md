# Using scoped indexes example.

The lock was generated with:
```console
:; rm -f 3rdparty/python/default.lock
:; time pants generate-lockfiles
17:40:17.00 [INFO] Canceled: Generate lockfile for python-default
17:40:17.00 [INFO] Canceled: Scheduling: Generate lockfile for python-default
17:40:21.43 [INFO] Completed: Generate lockfile for python-default
17:40:21.43 [INFO] Completed: Scheduling: Generate lockfile for python-default
17:40:21.43 [INFO] Wrote lockfile for the resolve `python-default` to 3rdparty/python/default.lock

Lockfile diff: 3rdparty/python/default.lock [python-default]

==                      Added dependencies                      ==

  filelock                       3.20.3
  fsspec                         2026.2.0
  jinja2                         3.1.6
  markupsafe                     3.0.3
  mpmath                         1.3.0
  networkx                       3.6.1
  numpy                          2.4.2
  pillow                         12.1.0
  setuptools                     81.0.0
  sympy                          1.14.0
  torch                          2.10.0
  torchvision                    0.25.0
  typing-extensions              4.15.0



real	0m4.573s
user	0m0.001s
sys	0m0.007s
```

N.B.: The Pants-generated lockfile diff does not know about split locks; so its output is
incomplete / buggy for split locks. See below for an accurate summary of the split lock contents.

The above takes advantage of the following config to get a ~fast resolve and support for split locks:
```toml
[python]
pip_version = "latest-compatible"

[pex-cli]
version = "v2.69.2"
known_versions = [
    "v2.69.2|macos_arm64|ba521d8665bf58f759ce7bf0ebb534a1f1e5006044be2e42e7a298ad4fbd2ec5|4937401",
    "v2.69.2|macos_x86_64|ba521d8665bf58f759ce7bf0ebb534a1f1e5006044be2e42e7a298ad4fbd2ec5|4937401",
    "v2.69.2|linux_x86_64|ba521d8665bf58f759ce7bf0ebb534a1f1e5006044be2e42e7a298ad4fbd2ec5|4937401",
    "v2.69.2|linux_arm64|ba521d8665bf58f759ce7bf0ebb534a1f1e5006044be2e42e7a298ad4fbd2ec5|4937401"
]
```

N.B.: Pex 2.69.2 is the 1st version where split locks work in the Pants context. You can use newer
Pex as well.

To prove out the split lock, you can run `./summarize-lock.sh`:
```json
{
  "marker": "platform_system == \"Linux\" and platform_python_implementation == \"CPython\" and python_full_version == \"3.12.*\"",
  "locked_requirements": [
    "filelock==3.20.3",
    "fsspec==2026.2.0",
    "jinja2==3.1.6",
    "markupsafe==3.0.3",
    "mpmath==1.3.0",
    "networkx==3.6.1",
    "numpy==2.4.2",
    "pillow==12.1.0",
    "setuptools==81.0.0",
    "sympy==1.14.0",
    "torch==2.10.0+cpu",
    "torchvision==0.25.0+cpu",
    "typing-extensions==4.15.0"
  ]
}
{
  "marker": "platform_system == \"Darwin\" and platform_python_implementation == \"CPython\" and python_full_version == \"3.12.*\"",
  "locked_requirements": [
    "filelock==3.20.3",
    "fsspec==2026.2.0",
    "jinja2==3.1.6",
    "markupsafe==3.0.3",
    "mpmath==1.3.0",
    "networkx==3.6.1",
    "numpy==2.4.2",
    "pillow==12.1.0",
    "setuptools==81.0.0",
    "sympy==1.14.0",
    "torch==2.10.0",
    "torchvision==0.25.0",
    "typing-extensions==4.15.0"
  ]
}
```
