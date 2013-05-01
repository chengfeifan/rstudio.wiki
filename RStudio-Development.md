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


