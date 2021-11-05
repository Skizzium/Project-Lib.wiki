Multi-Bar is a new type of Boss Bar introduced in 1.0.0 Beta #5.
It was added mainly to be utilized by the Friendly Skizzik and by other Multi-Part entities but it will be expanded soon enough.

## Usage
To turn a Boss Bar into a Multi-Bar you can simply use the `addMinibar` boss event property or the addMinibar method in PL_ServerBossEvent and pass a new instance of ServerMinibar.
The Mini-Bar on it's own takes in an entity and `Minibar.MinibarProperties`. The available properties are: `color` (HEX), `color` (`PL_BossEvent_PL_BossEventBarColor`). Same rendering rules as normal `BossEvent`s apply.

You'll also need to manually update the value in a similar fashion to the normal `BossEvent`s