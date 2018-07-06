Introduction
============

For a brief introduction to CMake, let's create a project with the following goals:

0. Build a library, `upper` which takes in a string and returns the uppercase version. Source for this library should
   be in its own folder.
1. Build a second library, `useless`, which concatenates a hardcoded string to an input parameter and then uses
   `upper` to convert the result to all uppercase characters prior to returning the result. Source for this library
   should be in its own folder.
1. The extra string in `useless` should be stored in its own source file, therefore showcasing multiple source files for
   a single target
1. Build an executable, `HelloWorld` that uses `useless` to print a useless "Hello, world!" message. Source for this
   executable can sit in the root directory.
1. Without modifying the build system, users of the build system should be able to turn on `-Wall` compile flag for all
   buid configurations, and `-Wextra` only for debug configurations. These flags, when enabled, should be applied to all
   build targets.
1. Use CMake's transitive dependency resolution to ensure that `HelloWorld` has the simplest possible build system
   configuration.
1. Public header files can go in a shared `include` folder under the root directory.
