![stability-wip](https://img.shields.io/static/v1?label=stability&message=wip&color=orange&style=flat)

Declarative plugins are SKSE plugins that utilize a system of integrating with SKSE by merely declaring blocks of code, rather than imperatively hooking into or registering for SKSE events. Declarative plugins are a feature imported from Fully Dynamic Game Engine's Trueflame static library, now brought natively into CommonLibSSE. The advantages of the declarative system are:

* Simpler integration with the SKSE lifecycle and SKSE's message bus.
* Inversion of control: you can declare multiple handlers for plugin load and messages which do not need to know anything about each other.
* Less boilerplate code.

The foundation of the declarative plugin system is the existing declarative CMake integration, which allows CMake to generate the entities in the final DLL which SKSE requires to identify your SKSE plugin. You can extend the CMake integration to support the declarative system by adding the `DECLARATIVE` option to `add_commonlibsse_plugin`.

```cmake
find_package(CommonLibSSE CONFIG REQUIRED)

add_commonlibsse_plugin(${PROJECT_NAME} DECLARATIVE
    SOURCES ${headers} ${sources}
)
```

Alternatively, the declarative plugin system can be enabled in code by using the macro `UseSKSEPluginLoader`, which should be placed in a single source file.

When the declarative system is enabled, you should remove your `SKSEPlugin_Load` function, since this function will be generated for you.

# Handling SKSE Plugin Loading
Traditionally integration with SKSE is done by exporting a function named `SKSEPlugin_Load`, which is invoked by SKSE. This single function must handle all loading logic, and is responsible for initializing anything else in your plugin, requiring it to know of and call to any components in your project that need initialized.

In the declarative system, you can instead use the macro `OnSKSEPluginLoad()`, which generates a load handler. You can use this macro any number of times, across any number of separate source files (they should never be put into a header file, as this can result in name conflicts in the generated code). This macro takes an argument which is a signed 64-bit integer, indicating its load priority. Load handlers with a lower number are executed first. At priority 0, the declarative system will automatically invoke `SKSE::Init()` for you (you should not call it yourself in any of your handlers). Therefore, negative priorities are considered extra-early handlers, and should typically be used only to initialize logging so that you get the logging built into the declarative system starting at priority 0. Optionally, a second argument can be provided with the name of the `const SKSE::LoadInterface&` variable, received from SKSE.

```c++
OnSKSEPluginLoad(10) {
    // Runs first.
}

OnSKSEPluginLoad(20, skse) {
    // Runs second.
}
```

When SKSE loads your plugin, the declarative system will handle all of the work of invoking all the load handlers in the correct order, as well as initializing SKSE, and setting up declarative messaging (more on that below). The declarative loader includes logging, but runs all negatively-valued priority handlers before logging the plugin startup and continuing with the remaining handlers. For convenience, the following additional macros are provided:

* `OnSKSEPluginInit([varName])`: Synonym for `OnSKSEPluginLoad((std::numeric_limits<std::int64_t>::min)(), varName)`, therefore runs before any other logic in the declarative loader (should typically be used only to initialize logging).
* `OnSKSEPluginLoading([varName])`: Synonym for `OnSKSEPluginLoad(0, varName)`, therefore the first "normal" handlers that will run, after plugin startup is logged.
* `OnSKSEPluginLoaded([varName])`: Synonym for `OnSKSEPluginLoad((std::numeric_limits<std::int64_t>::max)(), varName)`, therefore runs after all other handlers.

If two handlers have the same priority, their order of execution relative to each other is undefined.

For the majority of plugins it should be sufficient (to emulate the traditional pre-AE behavior of most plugin authors, in which logging is initialized early in `SKSEPlugin_Query`), to only use a single `OnSKSEPluginInit` handler that initializes logging, and then use `OnSKSEPluginLoaded` for all other handlers.

## Reporting Incompatibility
Unlike `SKSEPlugin_Load`, declarative handlers do not return any value. Any handler can throw an exception, which will indicate an error during loading. For AE runtimes, this results in a modal dialog from SKSE reporting the plugin failed to load. The special exception type `SKSE::PluginIncompatible` accomplishes the equivalent of returning `false` from `SKSEPlugin_Load`, which fails the plugin loading without an error message to the user.

# Handling Messages
The declarative loader not only handles the lifecycle of the plugin, but also messages. A message handler is registered automatically to facilitate this (as a relative feature, CommonLibSSE NG supports registering multiple message listeners, so this does not prevent you from still registering listeners the imperative way). Message handlers use a priority system similar to that used for loading.

```c++
OnAnyPluginMessage("SKSE", 10, msg) {
    // Handle all message types.
}

OnAnyPluginMessage("SKSE", 20, msg) {
    // Handle all message types, after the above handler.
}

OnPluginMessage("SKSE", MessagingInterface::kDataLoaded, 15, msg) {
    // Only runs for kDataLoaded messages, between priorities 10 and 20.
}
```

This example shows how you can declaratively handle messages from SKSE (i.e. from the "SKSE" sender). The `Any` variant receives all messages, while the other only reacts to a specific single message type. Where the sender is "SKSE", you can simplify your handlers with the `SKSE` variant of the macros:

```c++
OnAnySKSEMessage(10, msg) {
    // Handle all message types.
}

OnAnySKSEMessage(20, msg) {
    // Handle all message types, after the above handler.
}

OnSKSEMessage(MessagingInterface::kDataLoaded, 15, msg) {
    // Only runs for kDataLoaded messages, between priorities 10 and 20.
}
```

Like loading handlers, there are aliases for certain priorities. `On*MessageReceiving` handlers are the minimum (most negative) priority, and run before all others, and `On*MessageReceived` is the maximum priority, running after all others. As with loading handlers, any number of message handlers can be declared in any number of source files (but they should not be used in header files).