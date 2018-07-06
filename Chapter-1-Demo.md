Introduction
============

For a brief introduction to CMake, let's create a project with the following goals:

0. Builds a library, `upper` which takes in a string and returns the uppercase version
1. Builds a second library, `useless`, which concatenates a hardcoded string to an input parameter and then uses
   `upper` to convert the result to all uppercase characters prior to returning the result
1. Builds an executable, `HelloWorld` that uses `useless` to print a useless "Hello, world!" message.
1. The extra string in `useless` should be stored in its own source file, therefore showcasing multiple source files for
   a single target
1. Without modifying the build system, users of the build system should be able to turn on `-Wall` compile flag for all
   buid configurations, and `-Wextra` only for debug configurations. These flags, when enabled, should be applied to all
   build targets.
1. CMake's use transitive dependency resolution should be used to ensure that `HelloWorld` has the minimal possible
   build system configuration.
