# What are Rain Packages

Rain Packages are zip files found at the rainc_home/packages/ directory and can be referenced in any rain file.

# How do I reference them

to reference rain packages, you first need to make an INCLUDE file.

This INCLUDE file can be anywhere, but mainly found in the same directory as your rain project. (You only need an INCLUDE file if you are building, if you are just running the project then it isn't needed)

The syntax of this INCLUDE file is:

    lorimepsum @ "packages/lorimepsum.zip"

Once this INCLUDE file is made, you can include your package in your rain files like this:

    ~incl/lorimepsum