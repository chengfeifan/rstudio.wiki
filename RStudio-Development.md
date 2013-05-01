## Overview

This document describes how to configure a Linux, OS X, or Windows system to do RStudio development. After installing required dependencies for your target platform you should install the recommended development tools and review the section on iterative development to understand the optimal development workflow.

## Getting the Code

You should start by cloning the RStudio repository (either the main repository or a fork you've setup for development). To clone a read-only copy:

```text
git clone https://github.com/rstudio/rstudio.git
```

If you have push access then you can clone using:

```text
git clone git@github.com:rstudio/rstudio.git
```

## Installing Dependencies

### Installing R

On all platforms you need to install a version of R to target development against. RStudio is compatible with R version 2.11.1 or later. You can download the latest version of R here [http://cran.rstudio.com/](http://cran.rstudio.com/). To install older versions of R for your platform see the following links:

**Linux (Source)**

- [Current version](http://cran.rstudio.com/)
- [Older versions](http://cran.rstudio.com/src/base/R-2/)
- [Development versions](http://cran.rstudio.com/Software/R/)

**Mac OS X**

- [Current version](http://cran.rstudio.com/bin/macosx/)
- [Older versions](http://cran.rstudio.com/bin/macosx/old/)
- [Development versions](http://http://r.research.att.com/)

**Windows**

- [Current version](http://cran.rstudio.com/bin/windows/base/)
- [Older versions](http://cran.rstudio.com/bin/windows/base/old/)
- [Development version (patched)](http://cran.rstudio.com/bin/windows/base/rpatched.html)
- [Development version](http://cran.rstudio.com/bin/windows/base/rdevel.html)

### Additional Dependencies (Linux)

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

### Additional Dependencies (Mac OS X)

#### C/C++ Tools

The C/C++ development tools required RStudio development can be obtained by installing the Command Line Tools for XCode. You can do this one of two ways. Either:

1. Download and install XCode from the Mac AppStore: [http://itunes.apple.com/us/app/xcode/id497799835?mt=12](http://itunes.apple.com/us/app/xcode/id497799835?mt=12)
2. Within XCode go to **Preferences : Downloads** and install the Command Line Tools

Or alternatively (for a smaller download size):

1. Register as an Apple Developer (free) here: [https://developer.apple.com/programs/register/](https://developer.apple.com/programs/register/)
2. Download the Command Line Tools for XCode appropriate for the version of OS X you are running from here: [https://developer.apple.com/downloads/](https://developer.apple.com/downloads/)

#### Other Dependencies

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




