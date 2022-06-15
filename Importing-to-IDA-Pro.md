![stability-wip](https://img.shields.io/static/v1?label=stability&message=wip&color=darkred&style=flat)

*This feature/guide is a work in progress and should not be used unless you intend to help bring it to completion.*

# Preparing CommonLibSSE NG
The CommonLibSSE headers can be imported into IDA Pro to populate the local types with the reverse engineered content. To do this, set up IDA Pro in the following way. This feature depends on the Clang support, and therefore requires that you prepare a CMake preset for a Clang build. It is recommended that you use `debug-clang-cl-vcpkg-all` for this. You only need to run the CMake configuration, not a full build. Using a Vcpkg preset is recommended over Conan, as it provides a unified include path for all of your dependencies, making your include path setup easier.

# Setting up IDA Pro
Next, in the disassembler view, go to the `Options->Compiler`. You should set the following options to fully parse the C++ headers:

* Set the `Source parser` option to `clang`.
* Set your `Includes` to `C:\Program Files\Microsoft Visual Studio\2022\Professional\VC\Tools\MSVC\14.32.31326\include;C:\Dev\CommonLibSSE-NG\build\debug-all-clangcl\vcpkg_installed\x64-windows-static-md\include;C:\Dev\CommonLibSSE-NG\include`, as an example. This is three include directories separated by a semicolon. The first is the full path your MSVC C++ standard library headers (the exact path varies depending on the specific Visual Studio version, and whether you have installed Community or Professional edition). The second path is to the includes prepared by Vcpkg for your CommonLibSSE NG project directory, and will depend on the path where you cloned CommonLibSSE NG. The final one is the path to the CommonLibSSE NG include files, which also uses the same base directory to which you cloned CommonLibSSE NG.
* Set your `Arguments` option to `-x c++ -std=c++20 -fms-compatibility -D_CRT_USE_BUILTIN_OFFSETOF -DENABLE_SKYRIM_AE`. The final argument specifies which Skyrim edition you are working with in IDA Pro. This should be `-DENABLE_SKYRIM_AE` for Skyrim AE (1.6.x), `-DENABLE_SKYRIM_SE` for Skyrim SE (1.5.x), and `-DENABLE_SKYRIM_VR` for Skyrim VR.

Now go to `File->Load File->Parse C header file...`. Select the `include\RE\Skyrim.h` file from inside your CommonLibSSE NG directory. IDA Pro will parse the files and all the types will be added to your local types.