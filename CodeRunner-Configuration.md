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


