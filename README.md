# MSVC1400-SP1
Provides MSVC Optimizing Compiler Version 14.00.50727.762 for 80x86

Source of binaries: https://archive.org/download/msdn-full/Visual%20Studio%202005/

## Updated runtime libraries
The static runtime for x86 (`VC/lib/libcmt.lib`, `libcpmt.lib`, `oldnames.lib` and the two .pdb files) is not the one of
SP1 but the one of the security update KB2538218 (8.0.50727.6195), because Stronghold Crusader was linked with it.
The compiler, the linker, the headers and all other libraries are those of SP1.

`VC/lib/sp1` keeps the static runtime of SP1 itself (8.0.50727.762), which some language versions of the game were
linked with; a build that needs it puts the folder before the others on the linker's library path.

Source: https://www.microsoft.com/en-sa/download/details.aspx?id=26401 (the package for Visual Studio 2005 SP1)
