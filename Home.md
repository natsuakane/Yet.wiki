# Welcome to the Yet wiki!

Yet is a functional language, virtual environment, and virtual machine language that has a notation similar to mathematical expressions.
In Yet, functions can be defined almost in the same way as formulas, and are highly compatible.
In addition, the Yet language is converted to the Yet virtual machine language by the compiler, and the Yet virtual machine language can be executed on the Yet virtual environment.
Furthermore, by adding the ` -L ` option to the compiler, you can transpile to Lisp language.
Yet is aimed at beginners in programming to learn a functional language and a low-level language at the same time.

## Index
 * How to run Yet
 * Simple calculations
 * Function
 * Input/Output
 * Conditional branching and repetition
 * Macros, includes, and operator definitions

## How to run Yet

The Yet is a compiled language, so it must first be compiled into a virtual machine language and then run in a virtual environment.
Compilation can be done in the terminal.
The compilation command is as follows.

```yetc -o VIRTUALMACHINELANGUAGEFILENAME.ye PROGRAMFILENAME.yet```

If you want to output the assembly

```yetc -p -o VIRTUALMACHINELANGUAGEFILENAME.ye PROGRAMFILENAME.yet```

The virtual machine language file can be executed with the following command.

```yet VIRTUALMACHINELANGUAGEFILENAME.ye```