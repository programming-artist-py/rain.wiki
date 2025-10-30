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