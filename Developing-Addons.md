If you want to release a set of custom effects as your own mod (e.g., to add effects compatible with another mod) or use Lua, creating an addon is the best approach.

In this context, an addon is simply **a mod that depends on Chaos Mod**, primarily for adding new effects (or potentially doing other unsupported things, hehe).

For **RedScript-based addons** effects function exactly like non-addon effects, just released as separate mod. See [Developing Effects](./Developing-Effects) for details.

Below is an example of an addon in **CET Lua**. Most of the logic is the same as a [RedScript effect](./Developing-Effects).
LuaLS typings are defined in [scripts/cet/effect.lua](../blob/master/scripts/cet/effect.lua), use them to see what properties are available.

```lua
-- init.lua

registerForEvent("onInit", function()
    --- Import the ChaosMod to interact with it
    --- @type ChaosMod
    local ChaosMod = GetMod("ChaosMod2077")

    -- Register an effect (you can call this multiple times to register more)
    ChaosMod.RegisterEffect({
        -- Unique ID of your effect; add an onscreen translation (in this case the key would be `ChaosMod-Effects-MyLua`)
        id = "MyLua",
        duration = ChaosMod.ChaosTimedType.Short,
        onStart = function()
            print("MyLua effect started")
        end,
        onStop = function()
            print("MyLua effect ended")
        end
    })
end)
```
