## Installing R

On all platforms you need to install a version of R to target development against (RStudio is compatible with R version 2.11.1 or later). The following are links to the installers for current, older, and development versions of R for all supported platforms.

### Linux (Source)

- [Current version](http://cran.rstudio.com/)
- [Older versions](http://cran.rstudio.com/src/base/R-2/)
- [Development versions](http://cran.rstudio.com/Software/R/)

### Mac OS X

- [Current version](http://cran.rstudio.com/bin/macosx/)
- [Older versions](http://cran.rstudio.com/bin/macosx/old/)
- [Development versions](http://http://r.research.att.com/)

### Windows

- [Current version](http://cran.rstudio.com/bin/windows/base/)
- [Older versions](http://cran.rstudio.com/bin/windows/base/old/)
- [Development version (patched)](http://cran.rstudio.com/bin/windows/base/rpatched.html)
- [Development version (future)](http://cran.rstudio.com/bin/windows/base/rdevel.html)

## Additional Dependencies (Linux)

On Linux all dependencies can be installed installed using the scripts in:

```text
rstudio/
  dependencies/
    linux/
```

There is a separate script for systems with debian, yum, or zypper based package management. For example, to install dependencies for debian systems:

```text
./install-dependencies-debian
```

Finally, note that RStudio does not currently compile on Linux with `gcc` version 4.8 or newer. Ubuntu ships with `gcc` 4.8 starting in Ubuntu 13.10. 

Run `gcc --version` to see what version is current on your system. On most systems, you can install `gcc` 4.7 (e.g. on Debian-based systems `apt-get install gcc-4.7`) side-by-side with the newer compiler. 

## Additional Dependencies (Mac OS X)

### C/C++ Tools

The C/C++ development tools required RStudio development can be obtained by installing the Command Line Tools for XCode. You can do this one of two ways. Either:

1. Download and install XCode from the Mac AppStore: [http://itunes.apple.com/us/app/xcode/id497799835?mt=12](http://itunes.apple.com/us/app/xcode/id497799835?mt=12)
2. Within XCode go to **Preferences : Downloads** and install the Command Line Tools

Or alternatively (for a smaller download size):

1. Register as an Apple Developer (free) here: [https://developer.apple.com/programs/register/](https://developer.apple.com/programs/register/)
2. Download the Command Line Tools for XCode appropriate for the version of OS X you are running from here: [https://developer.apple.com/downloads/](https://developer.apple.com/downloads/)

### Other Dependencies

You should install the latest version of CMake from here:

- [CMake Download](http://www.cmake.org/cmake/resources/software.html)

Finally, you can install the remaining dependencies (including the Boost C++ libraries) using the script at:

```text
rstudio
   dependencies
      osx
```

You should switch to this directory and then execute:

```text
./install-dependencies-osx
```

## Additional Dependencies (Windows)

### Qt SDK

You should install the QtSDK from this URL:

[https://s3.amazonaws.com/rstudio-buildtools/QtSdk-online-win-x86-v1_2_1.exe](https://s3.amazonaws.com/rstudio-buildtools/QtSdk-online-win-x86-v1_2_1.exe)

Note that Mingw 4.4 and the MinGW version of Qt are not installed by default so you need to perform a custom installation. The user-interface for selecting the MinGW version of Qt looks like this:

![qtmingw1](http://rstudioblog.files.wordpress.com/2013/05/qtmingw1.png)

The user interface for specifying the installation of the Mingw 4.4 compiler looks like this:

![qtmingw2](http://rstudioblog.files.wordpress.com/2013/05/qtmingw2.png)

- Under Development Tools, select the MinGW variant of the Qt
framework (the last of the variants listed)
- Under Miscellaneous, specify that Mingw4.4 be installed

### Qt Framework

RStudio is built against version 4.8.3 of the Qt Framework, which you can install from here: [Qt Framework 4.8.3](http://download.qt-project.org/archive/qt/4.8/4.8.3/qt-win-opensource-4.8.3-mingw.exe)

The Qt framework installer won't know where MinGW is installed. Point it at the installation of MinGW created in the previous step (usually C:\QtSDK\mingw). 

### CMake

You should install the latest version of CMake from here: [CMake Download](http://www.cmake.org/cmake/resources/software.html)

**NOTE**: You should choose the "Add to system path" option during the installation.

### Java Tools

In order to build the RStudio client GWT code, you need a JDK as well as the Ant build tool. You can install these tools from the following URLs:

- [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [http://code.google.com/p/winant](http://code.google.com/p/winant)

### Installer Tools

If you want to build RStudio installers for Windows, you should also install the Nullsoft Installer System (NSIS) from here: [http://nsis.sourceforge.net](http://nsis.sourceforge.net)

### Other Dependencies

You can install the remaining dependencies (including the Boost C++ libraries) using the script at:

```text
rstudio
   dependencies
      windows
```

You should switch to this directory and then execute:

```text
install-dependencies.cmd
```

### Updating the System Path

Building RStudio requires that the CMake, Qt, and MingGW executables be 
accessible via the system path (note that CMake should already be accessible
via the CMake installer if the "Add to system path" option was chosen during
installation). For Qt and MinGW you should ensure that the following 
additional directories are available on the path:

```text
C:\QtSDK\mingw\bin
C:\Qt\4.8.3\bin
```

Finally, you should also ensure that your R installation's bin directory is on the system path. For example:

```text
C:\Program Files\R\R-2.15.1\bin\i386
```

### Miscellaneous

- When setting up `Qt Creator` for the project, you may need to explicitly set the `gcc.exe` and `g++.exe` compilers (especially if you already have `Rtools` in your path!). Furthermore, `cmake` expects unix-style path separators (`/)` or escaped Windows-style path separators (`\\`). The following invocation should prepare RStudio for development with `Qt Creator` (assuming you followed the steps as above):

    `cmake ../cpp -G"MinGW Makefiles" -DCMAKE_C_COMPILER=C:/QtSDK/mingw/bin/gcc.exe -DCMAKE_CXX_COMPILER=C:/QtSDK/mingw/bin/g++.exe`

- Prefer installing R in the default location (ie, `C:\Program Files\R`) so that `cmake` can find it easily. Otherwise, you can try setting the `LIBR_HOME` variable to point to the R directory you wish to use.

- On launching `rstudio.exe`, you may be met with a blank screen. If this happens, first launch `rstudio.exe` by CTRL-clicking on it, and then select a 32-bit flavor of R. After this, the invocation `desktop\rstudio.exe` should successfully launch RStudio.