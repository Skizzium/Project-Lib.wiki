Everyone knows about them, they're something standard and very important in a boss fight.
Our current implementation of boss bars is based heavily on vanilla. The only two differences are the networking code and the colors / overlays.

In this page, we'll tell you how to use our implementation and we'll give you some examples.
For more examples, check out the vanilla boss bars in the WitherBoss and the EnderDragon classes. Keep in mind you need to use our BossEvent classes instead of the ones used in vanilla.
You can also check out [Skizzik & Co.](https://github.com/Skizzium/Project-Apple) for more examples.

## Basic Usage
You'll need to create a new field in your entity's class that will store your boss bar.
You can define the display name and the visual (and audio) properties of your bar. You must also pass your entity.<br>
The available properties are: Darken Screen, Create World Fog, Music, Custom Color, Color, Overlay.
You can set these properties by calling their individual methods in a similar fashion to the ItemProperties.
```java
private final PL_ServerBossEvent bossBar = new PL_ServerBossEvent(this, this.getDisplayName(), new PL_BossEvent.BossEventProperties());
```
After that, you need to make the boss bar render in and out if the players are near your boss. This is done by using the `Entity#startSeenByPlayer` and the `Entity#stopSeenByPlayer` methods.
```java
@Override
public void startSeenByPlayer(ServerPlayer serverPlayer) {
    super.startSeenByPlayer(serverPlayer);
    this.bossBar.addPlayer(serverPlayer);
}
```
```java
@Override
public void stopSeenByPlayer(ServerPlayer serverPlayer) {
    super.stopSeenByPlayer(serverPlayer);
    this.bossBar.removePlayer(serverPlayer);
}
```
You'll also need to update your boss bar's progress every tick. You can do that by dividing you entity's current health by it's max health.
```java
this.bossBar.setProgress(this.getHealth() / this.getMaxHealth());
```

## Custom Colors
Tired of the defaults? Well now you have the whole RGB (HEX in this case) palette available to you!<br>
You can either pass your HEX when creating the bar instead of passing a value from the color enum
or instead, you can set it via `PL_ServerBossEvent#setCustomColor`. You can also set it to null to remove the custom coloring.
If a custom color is not defined, the color from the color enum will be used. If that isn't defined either, the boss bar will fall back to
the white template bar.

## Changing the properties
You can change your boss bar's properties at any time you want by calling the property's corresponding method.<br>
Keep in mind `PL_ServerBossEvent#setProgress` needs a float between 0.0F and 1.0F and not a percentage.<br>
Also, you can pass null in `PL_ServerBossEvent#setMusic` to stop the sound.

## Multi-Bar
Multi-Bar is a new type of Boss Bar introduced in 1.0.0 Beta #5.
It was added mainly to be utilized by the Friendly Skizzik and by other Multi-Part entities but it will be expanded soon enough.<br>
Currently, the Multi-Bar works properly only with 5 Mini-Bars. No more, no less.

### Usage
To turn a Boss Bar into a Multi-Bar you can simply use the `addMinibar` boss event property or the addMinibar method in PL_ServerBossEvent and pass a new instance of ServerMinibar.
The Mini-Bar on it's own takes in an entity and `Minibar.MinibarProperties`. The available properties are: `color` (HEX), `color` (`PL_BossEvent_PL_BossEventBarColor`). Same rendering rules as normal `BossEvent`s apply.

You'll also need to manually update the value in a similar fashion to the normal `BossEvent`s