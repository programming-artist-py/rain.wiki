# What is Rain (indepth)

Rain is a simplistic and lightweight programming language made in python, in Rain you can define objects, call them and also reference other files.

## defining objects

To define an object you use this syntax:

    :object_name {
    }

## what do objects, do?

inside of objects you can use a list of commands with arguments, an example:

    :example_object {
        SET a 5
        SET b 2
        ADD c b a
        PRINT c
    }

## How do I call these objects:

to call objects you use this syntax:

    object_name:

## Mutable variables

mutable variables are standard variables that change each time an object is called, a similar idea would be defining an object with inputs in python.

mutable variables follow an index pattern meaning:

    :object {
        # set a to mutable variable 1
        SET a (1) 
        # set b to mutable variable 2
        SET b (2)
        PRINT a
        PRINT b
    }
    object:("Hello,"; "World!")

In this instance, the first input given when calling the object is mapped to mutable variable one, (1), and the second input given is mapped to mutable variable two, (2), which can be used in the object by giving the index of the input inside of parenthesis.

## referencing other files
(referencing packages are only in 0.2.0+)
to reference other rain files, you will first need to have both rain files in the same directory, once this is done you can reference the other file by using this syntax:

    ~filename

this will import all of the objects and calls into the runtime and allow you to use them in the main file.
(references are defined outside of objects, not inside them)

## Inheratance
(only in 0.3.0+)
To make an object inherit another object's variables (even mutable ones!) you can make a child object using this syntax:

    # parent object
    :object{
        SET a (1)
    }
    # child object
    :child >> object{
        PRINT a
    }
    object:("Hello, ")
    child:
    object:("World")
    child:

(Note: mutable variables only pass down to the child object after calling the parent object.)