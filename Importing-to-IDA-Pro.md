![stability-stable](https://img.shields.io/static/v1?label=stability&message=stable&color=dimgreen&style=flat)

The CommonLibSSE debug symbols can be imported into IDA Pro to populate the local types with the reverse engineered content. You will need to do a build of CommonLibSSE first. It is recommended that you use `debug-msvc-vcpkg-all` for this (or at least use a debug, MSVC build). You will need to run the CMake configuration and build the project.

Once the build is complete, in IDA Pro, go to `File->Load File->PDB file...`. In the dialog that appears, check `Types Only`. Find the path to the PDB created by the build. This will be at `C:\Path\To\CommonLibSSE-NG\build\debug-msvc-vcpkg-all\CMakeFiles\CommonLibSSE.dir\CommonLibSSE.pdb`. The file will load and populate your Local Types with all types in CommonLibSSE, including vtables and their virtual functions.
