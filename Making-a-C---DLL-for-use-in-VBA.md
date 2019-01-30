# Intro

Information out there is confusing and contradictory (or at least difficult to reconcile). None of the 'walk-through' examples seem to work out of the box. There is evidence of significant differences between the different versions, especially of Visual Studio (examples from e.g. 2016 do not seem to work). 
The workflow below is what currently seems to work.

# Basic principles
* Use `Visual Studio` as IDE/builder.
* Use the approach with a DEF file.

# Setting up project
* Visual Studio: File > New > Project
  * Visual C++ > Windows Desktop > Windows Desktop Wizard
    * Change name and location
    * OK
  * Window opens: `Windows Desktop Project`
    * Select `.dll`
    * OK
    * --> `... .cpp` file should open with important line `#include "stdafx.h"`
* Visual Studio: File > New > File
  * Installed > General > Text File
  * Open 
  * --> `... .txt` opens
  * File > Save...As
  * Select same directory as `cpp` file
  * Save it with extension `def` (e.g. `DefFile.def`)
* Visual Studio: Project > ... Properties...
  * Configuration Properties > Linker > Input > Module Definition File
  * Enter name of `def` file (including extension)
  * OK

# Adding the minimum code
* `def` file: 
```

```




