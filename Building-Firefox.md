Source: https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build

This project's repository is a fork of gecko-dev, a mirror of Firefox source code. All you need to build Firefox is to clone this repository and following the instructions below.

The `mach` command is an utility command that automatizes many tasks related with building and launching Firefox nightly. To build Firefox simply run:

```bash
$ ./mach build
```

Depending on the your workstation or laptop feature, the process will take more or less time. Expect a long time in any case (between 30 min and 1 hour for a modern workstation).

Once the built process is completed, run the build:

```bash
$ ./mach run
```

To check how to run the web-platform-tests see: https://github.com/dpino/gecko-dev/wiki/Web-Platform-Tests:-An-introductory-Guide