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

## Prerequisites

### Dependencies

RStudio has a number of dependencies including CMake, Qt, Boost, and a variety of other libraries. You can install all of these dependencies by following the instructions in the [[Installing RStudio Dependencies]] article.

### C/C++ Tools

We strongly recommend the use of Qt Creator as a C/C++ IDE for RStudio development. It works well on all three target platforms, has very good support for CMake based projects, and has a deep set of features for productive C/C++ development.

On Windows, Qt Creator is installed automatically as part of installing dependencies. You can download Linux and Mac versions of Qt Creator here: [http://qt-project.org/downloads#qt-creator](http://qt-project.org/downloads#qt-creator)

To create a Qt Creator project for working with RStudio:

1. Invoke the **File -> Open File or Project...** menu
2. Choose the following CMake file: `rstudio/src/cpp/CMakeLists.txt`

You may also want to change the tab and indentation preferences to match the project standard of using 3 spaces for indentation.

### Java Tools

RStudio uses Google Web Toolkit for development of the Javascript client. This code can be found at:

```text
rstudio
   src
      gwt
```

The `gwt` directory includes project files for both Eclipse and IntelliJ. If you are using Eclipse then two additional steps are highly recommended:

1. Install the [Google Web Toolkit Eclipse Plugin](https://developers.google.com/eclipse/docs/getting_started)
2. Go to **Preferences -> Google -> Web Toolkit** and add the appropriate version of GWT located at `rstudio/src/gwt/lib/gwt`.

## Development Workflow






