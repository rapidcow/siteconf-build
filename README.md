# siteconf-build

[![Ubuntu](https://github.com/rapidcow/siteconf-build/actions/workflows/ubuntu.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/ubuntu.yml?query=branch%3Amaster)
[![Windows](https://github.com/rapidcow/siteconf-build/actions/workflows/windows.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/windows.yml?query=branch%3Amaster)
[![macOS (Intel)](https://github.com/rapidcow/siteconf-build/actions/workflows/macos.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/macos.yml?query=branch%3Amaster)
[![Alpine](https://github.com/rapidcow/siteconf-build/actions/workflows/alpine.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/alpine.yml?query=branch%3Amaster)
[![Arch Linux](https://github.com/rapidcow/siteconf-build/actions/workflows/arch.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/arch.yml?query=branch%3Amaster)
[![FreeBSD](https://github.com/rapidcow/siteconf-build/actions/workflows/freebsd.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/freebsd.yml?query=branch%3Amaster)
[![NetBSD](https://github.com/rapidcow/siteconf-build/actions/workflows/netbsd.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/netbsd.yml?query=branch%3Amaster)
[![Solaris](https://github.com/rapidcow/siteconf-build/actions/workflows/solaris.yml/badge.svg?branch=master)](https://github.com/rapidcow/siteconf-build/actions/workflows/solaris.yml?query=branch%3Amaster)

Run `make test` for the seven core siteconf packages and, when Ninja is available,
the `siteconf-ninja` extension. Unix CI also runs the redo, doit and Task suites.

## Run locally

Run `./smoke` to test the committed HEAD of `../siteconf`, or pass the path
to another clone with `./smoke /path/to/siteconf`. The script extracts that
commit into a temporary directory and uses siteconf’s `env.pl` to load the
packages built there. It exits on the first failure. With `KEEP_GOING=1`,
it tests every package, lists the ones that failed, and then exits with an error.

You need Git, tar, make, Perl and gettext. Install Ninja to exercise the Ninja backend.
To include the other backends locally, install apenwarr/redo, doit and Go Task,
then run `BACKENDS="redo doit task" ./smoke`.

Windows uses Strawberry Perl and sets `BUILD_MAKE` to the make program from Perl’s Config module.
It builds Task 3.55.0, installs doit 0.37.0 with pip, and runs the doit and
Task suites with `KEEP_GOING=1`. It does not run redo, which needs a POSIX system.
The workflows list the system and
Perl dependencies for each platform. Once those are available, the test runs
offline. [Build dependencies](.github/workflows/)

## Run on GitHub

Separate workflows test these packages on Ubuntu 24.04, Windows, macOS 15 (Intel), Alpine
Linux 3.23, rolling Arch Linux, FreeBSD, NetBSD, and Solaris. Alpine and Arch each run inside their
own distribution’s container on an Ubuntu runner. The BSD and Solaris jobs boot guest VMs and cache their installed dependencies.
The host downloads apenwarr/redo 0.42d and doit 0.37.0. Each Unix runner builds
redo with its own Python. The host builds Task 3.55.0 for Linux and macOS.
The BSD and Solaris jobs cross-compile Task 3.40.1 on Ubuntu because 3.55.0
fails to compile for NetBSD and Solaris. Set the GitHub Actions repository
variable `SKIP_VM_TASK` to `true` to skip the Task build and tests on all three
VMs. The other suites still run.

Click a platform’s badge to see its runs.

Pushes, pull requests, and the weekly Monday run at 06:23 UTC test siteconf
commit `4261ef49d8ed21967fc388ceb057fd47922dcdd4`.
To test another revision, use **Run workflow** and enter a branch, tag or commit
from rapidcow/siteconf that contains the core package directories.
The job needs only read access and uses no deployment credentials.

## Bump the CI revision

Run `./bump` to pin all platform workflows to the latest published siteconf
`master`. To choose a particular revision, run `./bump FULL_COMMIT_SHA`.
Review the diff, then commit and push it to start the CI runs.
The script uses Python 3 and Git.

## Reading a failure

The log shows the siteconf commit and prints each package name before running
its tests. To reproduce a failure, check out that commit in a local clone
and pass the clone’s path to `./smoke`.
