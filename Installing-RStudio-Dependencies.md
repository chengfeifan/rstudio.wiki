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

## Additional Dependencies (Mac OS X)

### C/C++ Tools

The C/C++ development tools required RStudio development can be obtained by installing the Command Line Tools for XCode. You can do this one of two ways. Either:

1. Download and install XCode from the Mac AppStore: [http://itunes.apple.com/us/app/xcode/id497799835?mt=12](http://itunes.apple.com/us/app/xcode/id497799835?mt=12)
2. Within XCode go to **Preferences : Downloads** and install the Command Line Tools

Or alternatively (for a smaller download size):

1. Register as an Apple Developer (free) here: [https://developer.apple.com/programs/register/](https://developer.apple.com/programs/register/)
2. Download the Command Line Tools for XCode appropriate for the version of OS X you are running from here: [https://developer.apple.com/downloads/](https://developer.apple.com/downloads/)

### Other Dependencies

You should install both Qt Creator and the Qt 4.8 framework. These can be downloaded here:

- [Qt Creator 2.7](http://download.qt-project.org/official_releases/qtcreator/2.7/2.7.0/qt-creator-mac-opensource-2.7.0.dmg)
- [Qt Framework 4.8.0](http://download.qt-project.org/official_releases/qt/4.8/4.8.0/qt-mac-opensource-4.8.0.dmg)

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

RStudio is built against version 4.8.3 of the Qt Framework, which you can install from here:

[Qt Framework 4.8.3](http://download.qt-project.org/official_releases/qt/4.8/4.8.3/qt-win-opensource-4.8.3-mingw.exe)

### CMake

You should install the latest version of CMake from here:

- [CMake Download](http://www.cmake.org/cmake/resources/software.html)

