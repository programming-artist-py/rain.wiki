# What are Rain Packages

Rain Packages are zip files found at the rainc_home/packages/ directory and can be referenced in any rain file.

# How do I reference them

to reference rain packages, you first need to make an INCLUDE file.

This INCLUDE file can be anywhere, but mainly found in the same directory as your rain project. (If you are on 0.2.0-0.3.0, you don't need an include file for running, only building but as of 0.3.5, you will need an include file in your project for running)

The syntax of this INCLUDE file is:

    lorimepsum @ "packages/lorimepsum.zip"

Once this INCLUDE file is made, you can include your package in your rain files like this:

    ~incl/lorimepsum

# how do I include my INCLUDE file when building (and running 0.3.5+)

to include it when building, just add -i INCLPATH to your build command, replace INCLPATH with the relative path to your INCLUDE file.

(only in 0.3.5+)
to include it when running, just add -i INCLPATH to your run command like when building.


if you are running 0.3.5+, you can also just use your global INCLUDE file, this can be done by doing exactly:

    -i rainc/incl/INCLUDE

this can potentially be slower to run since it will load every installed package, as apposed to only loading specified packages when using a local INCLUDE file.
(you can't use the global include file when building)