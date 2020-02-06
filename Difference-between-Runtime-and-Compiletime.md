Ceres is built as a flexible Lua runtime with a default **build script** bundled in for the intended use-case - building Warcraft III maps. A **build script** is nothing more than a Lua script that Ceres runs to **build** the map. To **build** the map means to take in some inputs (Lua sources, an existing Warcraft III map), process them with the **build script** and produce an **artifact**. An **artifact** is either a single `war3map.lua` script, a "dirmap" or an MPQ archive.

Because Ceres itself runs using Lua, but also produces Lua scripts for usage in the map, it is important to distinguish between **runtime code** and **compiletime code**.

Runtime code is Lua code that gets included into the map itself. This is the code that Warcraft III will run when your map is being played, and Warcraft III APIs will be available as usual. However, Ceres' APIs are not available to runtime code, with the exception of a few small things that Ceres bundles into your map.

Compiletime code is Lua code that is run **by Ceres itself** to build the map and produce an artifact. Regular Warcraft III APIs are not available to compiletime code, and instead a set of compiletime APIs is available. Compiletime code runs in two ways:

* Built-in build scripts and custom build scripts, which Ceres runs when you invoke `ceres build` or `ceres run`
* `compiletime()` macros in Lua code that is meant for inclusion in the map, which get run while Ceres is processing the file

`compiletime()` macros and build scripts share the same environment, meaning that they have the same set of APIs available to them, and variables set in build scripts can be accessed (and set) in `compiletime()` macros, and vice-versa. Whether to use one or the other largely depends on where you think the code best belongs.

`compiletime()` macros also "inject" the result of their computation into the emitted Lua code.

For example:
```lua
-- this code will run during the build process
-- and embed {1,2,3,4} in front of local a =
-- allowing you to inject data into the code
local a = compiletime(function()
    return {1, 2, 3, 4}
end)