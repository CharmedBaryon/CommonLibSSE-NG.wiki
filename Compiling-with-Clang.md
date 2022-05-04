# Clang Setup
To compile CommonLibSSE NG with Clang, an LLVM install with `clang-cl.exe` must be available in the path.

## Via Visual Studio
The simplest way to do this is to install LLVM/Clang through the Visual Studio Installer. In the installer, select Modify on your Visual Studio install. Then go to the "Individual components" tab. In this tab, you should enable the following two items:

* C++ Clang Compiler for Windows (13.0.0)
* C++ Clang-cl for v143 build tools (x64/x86)

Note: The specific versions of the Clang compiler and build tools referenced above may change over time.

After completing the install, restart your IDE if it was already running.

## Standalone Installation
You can also install LLVM separately. This is the best way to get the most up-to-date version. You can find LLVM releases on [their GitHub releases page](https://github.com/llvm/llvm-project/releases). Find the latest version and download the `LLVM-{version}-win64.exe` installer. Be sure to check the option to add LLVM to your `PATH` environment variable.

After completing the install, restart your IDE if it was already running.

# Clang CMake Presets
The CommonLibSSE project provides presets specifically for Clang. To build with Clang in Visual Studio, in your top menu bar, select a configuration preset that includes Clang (the most likely one you want will be `Debug-All-ClangCL` or `Release-All-ClangCL`). Select the build of the same name (it will be the only option for the build preset). If you are using Visual Studio Code, these options will be in the bottom status bar. In CLion, you should open your Settings (`File->Settings`) and then look under `Build, Execution, Deployment->CMake` to find your CMake profiles. Enable the `Debug-All-ClangCL` and `Release-All-ClangCL` (or any other presets you want; you can ignore the `-configure` presets). You will now build with Clang.