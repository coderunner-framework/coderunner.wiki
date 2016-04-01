Introduction
============

Creating a system module for a system that is not already supported is
an easy task, that requires little knowledge of Ruby. It requires the
implementation of a certain number of standard methods that are used by
CodeRunner to interface with the system. In general, one can start with
an existing system module and tweak it to work for the new system.

Step-by-Step
============

1.  Choose a system name, e.g. `hector`, `generic_linux`. It should be
    all lowercase letters, digits and underscores and shouldn't start
    with a digit.
2.  Find an existing system module for a system close to the new one.
    All system module files are in the folder `system_modules` in the
    CodeRunner folder. To find out where the CodeRunner folder is type
    `$ coderunner ld 'p SCRIPT_FOLDER'`.
3.  Copy that file, giving it the name of your new system, e.g.
    `generic_linux.rb`.
4.  Open the file.
5.  Rename the module correctly, using Ruby naming conventions: e.g. for
    the system `generic_linux` the name of the module is GenericLinux.
6.  Edit the methods so they work for your system.

Necessary Methods
=================

The methods that must be implemented are as follows:

`cancel_job`
------------

Cancel the current job. On HPC systems this is trivial. On Linux it is
slightly more complicated because of the way that the runs are executed,
but the `generic_linux` system file should work for all flavours of
Linux.

`error_file`
------------

Return the name of the file to which stderr is redirected.

`execute`
---------

Submit the job or simulation. On Linux this just means executing the
command to run the simulation. On HPC systems this involves generating a
batch file as well.

`queue_status`
--------------

Return a string containing a list of all relevent jobs still running.
The first item on each line must be the PID or job number (on HPC
systems).

`output_file`
-------------

Return the name of the file to which stdout is redirected.

`run_command`
-------------

Return string containing the command which will launch the simulation.

