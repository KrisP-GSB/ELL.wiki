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
LIBRARY "<name of project, no capitalisation needed>"
EXPORTS
  <names of functions (no ornamentation, new line for each function)>
```
* `cpp`file: 
  * Add functions
  * Put `__stdcall` before each function name

# Compilation
* Visual Studio: Build > Build solution (or F7)
* Check output window for success (`========== Build: 1 succeeded...`)

# VBA Import
* Suited office application (e.g. Excel): 
  * Create `xlsm` workbook (macro enabled)
  * Developer > Visual Basic
  * Insert > Module
  * Insert the following line (example): 
```VB
Private Declare Function <function name> Lib "<full path to file>.dll" (ByVal i As Integer) As Integer
```
  * Function should now be accessible in VBA
  * Note: 
    * `dll`path can be copied from the Visual Studio output window
    * ByVal for ordinary C++ parameters, ByRef for pointers
    * Types must match
    * `void` function is a `Sub` in VBA
    * Private/Public define scope
    * Use `Alias`if function names need to differ between C++ and VBA (alias is C++ name)
