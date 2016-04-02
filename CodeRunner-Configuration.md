## Introduction

CodeRunner global configuration is hierarchical. The hierarchy is:

1. The file `~/.coderunner/config.rb`
- The environment variable `CODE_RUNNER_OPTIONS`
- Individual environment variables such as `CODE_RUNNER_NO_REPO` or `CODE_RUNNER_SYSTEM`

All these are ways of changing the configuration stored in the hash `CodeRunner::GLOBAL_OPTIONS`.

A minimal `~/.coderunner/config.rb` looks like this:

~~~~~~~~~~~~~~~~~~~
CodeRunner::GLOBAL_OPTIONS={}
~~~~~~~~~~~~~~~~~~~

A minimal `CODE_RUNNER_OPTIONS` is '{}'.

## Setting an option

Here we show how to set an example option: `:system`. If you are on a high performance computer, you will typically want to get CodeRunner to use the appropriate system configuration module (e.g. which batch launcher to use, etc). You will therefore want to set the `:system` global option. You can do this in 3 ways.

Either edit `~/.coderunner/config.rb`

~~~~~~~~~~~~~~~~~~~
CodeRunner::GLOBAL_OPTIONS={system: "archer"}
~~~~~~~~~~~~~~~~~~~

or 

    export CODE_RUNNER_OPTIONS='{system: "archer"}'

or

    export CODE_RUNNER_SYSTEM=archer



 


