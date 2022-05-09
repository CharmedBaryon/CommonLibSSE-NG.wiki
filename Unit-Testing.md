![stability-experimental](https://img.shields.io/static/v1?label=stability&message=experimental&color=orange&style=flat)

# Running Without Skyrim
Historically, CommonLibSSE projects have had some difficulty running outside of a Skyrim process, due to the ease with which it is possible to trigger loading (or attempting to load) the Skyrim executable module to handle Address Library IDs and memory offsets. Projects which want to be able to run without a Skyrim process should be careful to avoid resolving `REL::ID`, `REL::Offset`, or other similar classes to an address. This includes avoiding the instantiation of any `REL::Relocation`. A good practice is to avoid static declarations at the namespace or class level, and instead access any of these through functions.

```c++
namespace MyPlugin
{
    REL::Relocation<void()> AFunction(REL::ID(123)); // Bad, forces loading REL::Module immediately during initialization, cannot be run without SkyrimSE.exe.

    // Better, REL::Module is not initialized unless and until this function is run.
    [[nodiscard]] inline const REL::Relocation<void()>& GetAFunction() noexcept
    {
        static REL::Relocation<void()> function(REL::ID(123));
        return function;
    }
}
```

# Running Tests That Need `REL::Module`
CommonLibSSE NG makes it possible to manually configure `REL::Module`, rather than tying it to a Skyrim executable module that created the current process. A prerequisite of this is that your test code must run to perform this configuration before any automatic initialization would take place. Automatic initialization of `REL::Module` happens when resolving an address, e.g. through construction of a `REL::Relocation`, without any prior manual initialization.

Manual initialization can occur in two ways. To manually initialize a generic `REL::Module`, you can call `REL::Module::initialize()`. The result of this call ensures the module instance is largely a blank, default value. This can be used if you expect access to `REL::Module` incidentally, but information from it will not be used during testing. Where a fully-realized `REL::Module` is needed, it is possible to force load a specific executable by calling `REL::Module::initialize(pathToFile)`. For example, `REL::Module::initialize(R"(C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition\SkyrimSE.exe)")`. If the file is found, it will be loaded into the current process (*but not run!*), and the `REL::Module` information will be initialized based on that executable appropriately. It is also possible to pass a second argument of type `REL::Module::Runtime` to force the runtime type.

Calls to `REL::Module::initialize()` can be done multiple times, which will reinitialize the module to its new state. As an alternative to an empty `initialize()` call `reset()` can be used as well, for clarity. There is no internal synchronization on (re)initializing `REL::Module`, and it is normally expected these operations will happen synchronously with sequential test runs, before or after each test or test suite.

# Limitations of Unit Testing
Certain functions or data from Skyrim that would be accessed through the relocation system may be accessible, but this will be limited. Actual interaction with the Skyrim executable should be considered a form of integration testing rather than unit testing. No state in Skyrim that comes from starting the engine, or loading game data, will be available.

Due to runtime optimizations made when using selective runtime targeting, `REL::Module` should not be mocked or injected for a runtime that CommonLibSSE NG is not compiled to support. Therefore it works best when run with support for multi-targeting all runtimes.