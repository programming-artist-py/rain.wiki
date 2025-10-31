Welcome to the rain wiki!

the rain project is comprised of two elements:

[Rain](https://github.com/programming-artist-py/rain/wiki/Rain) - a simplistic programming language designed in python

[RainC](https://github.com/programming-artist-py/rain/wiki/RainC) - a multitool-style CLI-based assistant.


0.1.0:

Main release, added the basic OOP-styled rain and the first two rainC tools: Rain Build and Rain Make. (+ Rain run but that is just Rain)

0.2.0:

Added file referencing, Rain Packages and a new rainC tool: Rain Package Manager/RPM. Also updated Rain Build to include Rain Packages.

0.3.0:

First part of the 3 series. Added inheritance between objects.

0.3.5:

Second part of the 3 series. Small update!
when running a project that uses rpm packages, you will now need to specify an include file. If you don't know how to structure one then you can use your global include list:

    rainc run main.rain -i rainc/incl/INCLUDE

this can be slower since it loads every package you have installed while when using a local include file, it can be faster since it only loads the specified packages.

0.4.0:

Added conditional objects and condition commands,
conditional objects are objects defined with a condition object with this syntax :conditional ?? condition.

conditional objects will only run when called AND if their corresponding condition object returns a true expression.

if a condition object doesn't have any condition commands (e.g: RET, EXST, etc) it will raise an error for an invalid condition object.

then for a condition object to return either a false or true expression it'll need to have RET or EXST return true or false.

For a more indepth version, read [Condition and Conditionals](https://github.com/programming-artist-py/rain/wiki/Rain#condition-and-conditionals)

0.4.5:

Added inline/single-line objects, these objects behave like normal ones but use this syntax:
:object {SET a "Hello, world!"; PRINT a}

Added ability for an object to inherit multiple objects:
:first {SET a 4}
:second {SET b 3}
:third >> first && second {ADD c a b; PRINT c}
third:

Added the rest of the maths commands:
SUB VAROUT VARINa VARINb *SUBtraction
MUL VAROUT VARINa VARINb *MULtiplication
DIV VAROUT VARINa VARINb *DIVision
MOD VAROUT VARINa VARINb *MODulo

Added call command:
CALL OBJNAME ARGS...
the first argument is the object name of which you want to call, the rest of the args act as mutable variables to that called object.

Added Rain.bat and Rain.cnf:

Rain.cnf is a config file that has two required values and variables, the required values are variables that need to be defined:
run_options and build_options, it's pretty much just rainc build/run + those options, any other value defined are variables that can be used inside of run_options and build_options.

Rain.bat is just a windows batch file that parse rain.cnf so that when you do ./rain.bat build, it uses your build_options (same for ./rain.bat run). I can't be bothered to make a Linux equivalent because first of all, I can't test whether the linux equivalent even works and second of all, you linux users are used to running long commands into your terminal.

Added local packages to RRT where now your INCL file can specify a relative path and it'll actually work for RRT instead of just RBT.

Updated RPM list to have the full path to the packages listed.