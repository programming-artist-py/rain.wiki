# What is RainC

RainC is a CLI tool designed as an assistant to Rain, it is made up of:

#### Rain Build Tool, RBT.
#### Rain Make Tool, RMT.
#### Rain Package Manager, RPM. *as of 0.2.0

# What is RBT / Rain Build Tool

RBT is a RainC tool that allows you to build your rain project into a single executable.

### Differences between 0.1.0 RBT and 0.2.0 RBT:

In 0.1.0 RBT / RBT1, it will build to a single executable that can be put anywhere and ran.

In 0.2.0 RBT / RBT2, it will build to a folder, containing an _internals and @BUILT_PACK folder, and an executable. The executable must be in the same folder as _internals and @BUILT_PACK* or else it won't work

*@BUILT_PACK can be removed and isn't needed if it is empty.

### Syntax

RBT has the following usage:

rainc build [-h] [-o OUTPUT] [-m] [--platform {win,linux}] [-c] [--clear] [-i INCLUDE] [file]

positional arguments:
  file                  The .rain file to compile (or file list if using --multiple)

options:
  -h, --help            show a help message and exits
  -o, --output OUTPUT   Output executable name (without extension)
  -m, --multiple        Enable multiple file mode (comma-separated list)
  --platform {win,linux}
                        Target platform: 'win' for .exe, 'linux' for .bin
  -c, --clean           Clean previous builds before compiling
  --clear               Clears previous builds and exits.
  -i, --include INCLUDE
                        Optional local INCLUDE file specifying packages to bundle with the build.

*-i/--include is only available on RBT2

# What is RMT / Rain Make Tool

Rain Make Tool sets up a simple rain project using a template

as of 0.4.5, RMT will contain a rain.bat and rain.cnf, take a look at the changelogs in [rain project wiki homepage](https://github.com/programming-artist-py/rain/wiki) for a basic understanding of them.

## Syntax

RMT has the following usage:
rainc make [-h] project_name

positional arguments:
  project_name  Name of the project folder to create

options:
  -h, --help    show a help message and exits

## Thats it for RMT!


# Rain Package Manager

As of 0.2.0, RainC will include a package manager. It allows you to easily share, install, and reference Rain packages in your projects.

## Features

- install - Installs a zip package from a github repo as a rain package, usage: rainc rpm install <pkg_name> <url>
- uninstall - Uninstalls a rain package, usage: rainc rpm uninstall <pkg_name>
- list - Lists every rain package installed, usage: rainc rpm list
- update - Updates the specified rain package from the specified url, usage: rainc rpm update <pkg_name> <url>
- clear - clears all rain packages installed and clears the global INCLUDE file of RainC
- help - Shows a help message.