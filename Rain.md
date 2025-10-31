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
(referencing packages is only in 0.2.0+, see [Using Rain Packages](https://github.com/programming-artist-py/rain/wiki/Using-Rain-Packages))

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

prior to 0.4.5, you can only inherit one object, 0.4.5+ you can inherit multiple objects using this syntax:

    :parent1 {SET a 4}
    :parent2 {SET b 2}
    :child >> parent1 && parent2 {MUL c a b; PRINT c}

## Condition and Conditionals
(only in 0.4.0+)

Condition is any object that has a condition command in it (e.g: RET, EXST, etc), Condition can be used to define Conditionals.

A conditional is any object that only runs when its corresponding condition has a condition command that gives a true expression.

A true expression is just when the arguments of the condition command are true.

To define a conditional object you could use this syntax:

    :condition {
        RET true
    }

    :conditional ?? condition {
        PRINT "condition is true"
    }

## Commands

### 0.1.0:

    ADD {VAROUT} {VARINa} {VARINb}

adds VARINa and VARINb and sets VAROUT to the solution

    SET {VAR} {VAL}

sets variable VAR to VAL

    PRINT {IN1} {IN2} {IN3} {INetc}

prints out every single argument given to it (has no argument limit)

### 0.2.0-0.3.5:

has the same commands as 0.1.0,

### 0.4.0:

has the same commands as the previous versions but also:

*condition commands are commands that can return an expression, this means any object that uses ?? on the object that has a condition command will be a conditional

    RET {expression}

this is a condition command*
every argument given to RET is seen as one expression so 4<x<10 is the exact same as 4 < x < 10, if the expression given is true, it'll return a true expression, if the expression given is false, it'll return a false expression.

    EXST {VAR}

this is a condition command*
it takes in a variable VAR, if VAR exists then it'll return a true expression, if it doesn't exist then it'll return a false expression.

### 0.4.5:

    CALL {OBJ} {args...}

this command calls the object OBJ, further arguments are used as mutable variables to the called object.

    SUB {VAROUT} {VARINa} {VARINb}

subtracts VARINa from VARINb and sets VAROUT to the solution

    MUL {VAROUT} {VARINa} {VARINb}

multiplies VARINa with VARINb and sets VAROUT to the solution

    DIV {VAROUT} {VARINa} {VARINb}

divides VARINa by VARINb and sets VAROUT to the solution

    MOD {VAROUT} {VARINa} {VARINb}

gets the remainder from VARINa divided by VARINb and sets VAROUT to the solution