Installation in 4 Easy Steps
============================

Installation should be very quick and easy on standard Unix systems. On HPC systems there will (as ever) undoubtedly be complications. The four basic steps are:

1.  Configure your system
2.  Install dependent libraries
3.  Install Ruby v 1.9.3
4.  Install coderunner

Linux and Mac OS X
------------------

### Step 1: Configuring your system

CodeRunner should install without custom configuration on Linux and Mac OS X (OS X install requires Developer Tools and Macports).

### Step 2: Installing dependent libraries

On Debian and derivatives (e.g. Ubuntu)

` $ sudo apt-get install libgsl*-dev gsl-bin # Where * is the latest version number`
` $ sudo apt-get install libnetcdf* libnetcdf-dev netcdf-bin`
` $ sudo apt-get install libyaml`

On Red-Hat type systems (e.g. openSUSE)

` $ sudo zypper install netcdf gsl libyaml`

On Mac OS X using [Macports]

` $ sudo port install netcdf gsl libyaml`

### Step 3: Installing Ruby

CodeRunner requires Ruby 1.9.1 or later (2.x + recommended). If you are intending to develop CodeRunner it is recommended that you use the Ruby Version Manager (RVM). If you just want to use it, it is quicker to use the system Ruby (you can always install RVM later). We give instructions for both options below.

#### Without RVM

Use your package manger to install Ruby 1.9.1 or higher

Linux:

`$ sudo [apt-get/zypper] install ruby1.9*`

Mac OS X (MacPorts)

`$ sudo port install ruby19`

*Make sure you are using the right version of Ruby!!*

`$ ruby -v`

#### Using RVM

1. Install RVM

RVM requires git to be installed.

`$ sudo [apt-get/zypper/port] install git`

On Linux

`$ curl -L get.rvm.io | bash -s stable`

On Mac OS X

`$ in progress`

2. Configure RVM

Add

`source ~/.rvm/scripts/rvm`
`rvm use 1.9.3 `

to you login script (e.g. `~/.bashrc`).

3. Install Ruby

`source ~/.rvm/scripts/rvm`
`rvm install 1.9.3`
`rvm use 1.9.3`

### Step 4: Install CodeRunner

NB: For non-Ruby folk, gem is the Ruby package manager.

#### Without RVM

`$ sudo gem* install coderunner # Where * should be replaced appropriately`
`   to use the right version of Ruby.`

#### With RVM

`$ gem install coderunner`

### The End

CodeRunner is now installed!

HPC Systems
-----------

Sadly, every HPC system has its own little quirks. We have tried to cover most eventualities, but there will always be exceptions and aggravations... queries, questions and bug reports welcome on the project forums.

### What needs to be achieved?

To get CodeRunner to work, one (as before) needs to achieve four things:

1.  The system configured appropriately (including allowing the dynamic loading of shared libraries; the use of the GNU (gcc) compilers where possible; a place to install the files; the appropriate folder added to $PATH).
2.  The NetCDF, GSL, libyaml and gnu readline *shared* libraries (there are still systems where they only make the static ones available), *and* their development header files.
3.  Ruby v 1.9.1 or higher installed (1.9.3 reccommended)
4.  

  [Macports]: http://www.macports.org/

pandoc 1.17.0.3

© 2013–2015 John MacFarlane
