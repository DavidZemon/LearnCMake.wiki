0. Introduction to CMake
   1. Define the problem CMake is solving
   1. Quick comparison with some other common tools
1. "Hello, world!"
   1. Create an executable
   1. Add a library
   1. Set global compiler flags
   1. User-configured `option`s
   1. Build types (Release/Debug)
   1. Inheriting properties from dependencies
      * Set compiler flags on targets
      * Declaring dependencies
      * BONUS: Graphviz for visual dependency tree
1. In-Depth Syntax
   1. Variables
   1. `if` & `foreach`
   1. Generator Expressions
   1. Macros
   1. Functions
1. Importing Dependencies: `find_package` Function
   1. General usage
   1. Custom packages
      * Making use of exported targets
      * Making use of `find_*` functions:
        * find_file
        * find_library
        * find_path
        * find_program
1. Installing Software
   1. `install()` Function
   1. Exported targets
1. Packaging Software
   1. Archive
   1. RPM & DEB
   1. NSIS (Windows *.exe format)
   1. Others...
1. Miscellaneous
   1. Cross-compiling/Custom Toolchain files
   1. Generating files during CMake execution
   1. Custom targets
   1. Executing processes during CMake execution