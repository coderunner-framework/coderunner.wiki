
**Welcome to the CodeRunner wiki!**

What is CodeRunner?
-------------------

CodeRunner is a framework for the automated running and analysis of simulations. It automatically generates any necessary input files, organises the output data and analyses it. Because it is a modular system, it can easily be customised to work with any system and any simulation code. One of its greatest strengths is that it is independent of any one simulation code; thus it can easily plot and compare the data from different codes.

No more endless disorganised folders containing runs that you cannot remember! No more obscure scripts for submitting runs on a myriad of different HPC systems. No more copying and pasting columns of data from different files in order to plot them!

When plotting graphs CodeRunner collects data and stores it in a software independent form called a graphkit. This means that CodeRunner is not tied to a particular plotting or visualisation package. These graphkits will eventually be able to interface with most popular visualisation packages.

CodeRunner is currently very much an alpha. However, though it is early in the development process, it is fully functional and ready for use.

The CodeRunner Doctrine
-----------------------

CodeRunner strives to always satisfy the following formula:

  
*Standard tasks should be easy; non-standard tasks should be possible*

Using CodeRunner the basic tasks of running simulations and performing standard analyis and plotting simple graphs are very easy to do. If you want to run some complicated analysis, or plot a customised graph, it is perfectly possible, but will require a little more work.

CodeRunner at a Glance
----------------------

Using CodeRunner you can:

-   Submit simulation runs in a single line

`$ coderunner sub -p '{a: 20, b: 30}' -n 4x8 -W 500`

-   Plot graphs in a single line

`$ coderunner plot -g eigenfunction`

-   Get a useful summary of all simulations in a given folder

`$ coderunner st `

CodeRunner

-   Automatically analyses results
-   Automatically organises run data

Quick Reference
---------------

### Using CodeRunner

[Installing CodeRunner]

[CodeRunner Tutorial] - Quickly get to grips with CodeRunner basics.

[CodeRunner Command Line Manual]

### Learning about CodeRunner

[Understanding the CodeRunner Framework] - Learn more about the way that CodeRunner works.

[API (rdoc) Documentation] - Source code documentation.

[Glossary] - A dictionary of CodeRunner jargon.

### Developing CodeRunner

[Creating a new system module] - How to add support for a system that CodeRunner currently does not support.

[Creating a new code module] - How to add support for a code that CodeRunner currently does not support.

Credits
-------

CodeRunner is currently being developed by Edmund Highcock (University of Oxford).

If you would like to get involved please go to the [sourceforge home page].

MediaWiki Help
--------------

Consult the \[<http://meta.wiki>

  [Installing CodeRunner]: Installing_CodeRunner "wikilink"
  [CodeRunner Tutorial]: CodeRunner_Tutorial "wikilink"
  [CodeRunner Command Line Manual]: CodeRunner_Command_Line_Manual "wikilink"
  [Understanding the CodeRunner Framework]: Understanding_the_CodeRunner_Framework "wikilink"
  [API (rdoc) Documentation]: http://coderunner.sourceforge.net/api_documentation/
  [Glossary]: Glossary "wikilink"
  [Creating a new system module]: Creating_a_new_system_module "wikilink"
  [Creating a new code module]: Creating_a_new_code_module "wikilink"
  [sourceforge home page]: http://sourceforge.net/projects/coderunner/

pandoc 1.17.0.3

© 2013–2015 John MacFarlane
