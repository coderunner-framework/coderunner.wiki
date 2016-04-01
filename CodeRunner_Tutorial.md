
Introduction
============

This tutorial is designed to take you from knowing nothing about CodeRunner to being able to use all of the standard CodeRunner commands. It takes about 20 minutes. Once you have completed this tutorial, you will have seen a large part of what CodeRunner can do, admittedly in a very simple test case. Before starting, you need to install CodeRunner: see [Installing CodeRunner].

For quick reference, you can look up commands and options in the CodeRunner manual:

`$ coderunner man | less`

However, the manual is a very terse summary. This tutorial should be much easier to follow.

Setting Up
==========

All of these examples actually work, as they actually form part of the CodeRunner test suite. To start with, go to and empty folder.

First up, we need to compile the example program that we are going to use for this tutorial. This is a ridiculously trivial program written in C++. All it does is calculate the volume of a cube (strictly speaking a cuboid), given the three sides. It will also do a couple of other random things, like sleep for a given period.

`$ coderunner gencc   # Generates the cubecalc source code file`
`$ g++ cubecalc.cc -o cubecalc   # Replace g++ by whatever your C++ compiler is.`

So we now have our trivial program. Now we need to set up the root folder. The root folder is a very important concept in CodeRunner. All runs inside the root folder should be from one simulation code, and all have a unique id. In general, you can't copy runs from one root folder into another root folder. We're going to call this folder 'simulations', but it can be called anything.

`$ mkdir simulations`
`$ cd simulations`

Now we need to set up the root folder. We do this by issuing the status command, and at the same time telling CodeRunner what code we are using in this folder, where the executable for this code is, and (in this case) which modlet to use. The code should correspond to a code module to be found in the folder code\_modules in the CodeRunner source directory. If you look inside code\_modules, you will see a folder called 'cubecalc', containing a file called 'cubecalc.rb', which is the module that allows CodeRunner to run and analyse our example code. Modlets are a feature of CodeRunner which allow a given code module to be further customised in different circumstances. They are are more advanced topic, which we will address later. So for now, we use the modlet called 'empty', which does nothing.

`$ coderunner st -C cubecalc -m empty -X ../cubecalc `

Now have look at what is inside the folder.

`$ ls -a`

Have a look at the file .code\_runner\_script\_defaults.rb

`$ more .code_runner_script_defaults.rb`

We can see that all the properties we've just specified have been stored. There will be no need to specify the C, m and X flags again unless we want to change any of these properties.

Submitting Runs
===============

We are now ready to submit a run. First of all test submission, using the T flag.

`$ coderunner sub -T`

Look inside the root folder.

  [Installing CodeRunner]: Installing_CodeRunner "wikilink"

pandoc 1.17.0.3

© 2013–2015 John MacFarlane
