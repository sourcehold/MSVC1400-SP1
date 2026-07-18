# Patches
This folder contains patches for getting MSVC1400-SP1 working in the following environments:
- Linux wine: Copy the VC directory into the repository root, because wine has an annoying bug with [mt.exe](https://www.winehq.org/pipermail/wine-bugs/2012-January/307592.html). Note that to get the full stack working, install Windows [cmake](https://github.com/Kitware/CMake/releases/download/v4.4.0/cmake-4.4.0-windows-x86_64.msi) from a wine windows command prompt (`wine cmd`).
