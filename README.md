# plugin.togohq (publisherId `ai.togohq`)

Product analytics for Solar2D games on iOS and Android, from [Togo AI](https://www.togohq.ai). A Lua
API over the Togo iOS and Android SDKs: events, player identity, person properties and A/B
experiments. The offline queue, sessions, consent and the app lifecycle events are handled by the
native SDKs. Current version: 1.2.0.

Platforms: iOS, Android, and the macOS and Windows Simulators. In the Simulator every call does
nothing and says so once, so the game's code runs unchanged; events are sent from a device build.

## build.settings

```lua
settings =
{
    plugins =
    {
        ["plugin.togohq"] = { publisherId = "ai.togohq" },
    },
    iphone = { plist = { MinimumOSVersion = "15.0" } },
    android = { minSdkVersion = "21" },
}
```

The plugin needs iOS 15 and Android 5.0 (API 21), the minimums of the SDKs underneath. On Android it
brings the Togo Android SDK, `ai.togohq:sdk-android`, from `https://maven.togohq.ai`.

```lua
local togo = require "plugin.togohq"

togo.init{ writeKey = "togo_pkl_..." }
togo.track( "level_complete", { level = 3, stars = 2 } )
togo.identify( "player-1842" )
```

To stay on one release, add `version = "vN"` to the entry, with a tag from this repository's
Releases page.

## Links

- Setup guide: https://www.togohq.ai/docs/solar2d
- API reference: https://www.togohq.ai/docs/reference/sdk-solar2d
- Source, changelog and issues: https://github.com/togohq/sdk-solar2d

## License

Apache-2.0. See [LICENSE.md](LICENSE.md).
