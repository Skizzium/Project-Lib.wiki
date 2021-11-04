Everyone knows about them, they're something standard and very important in a boss fight.
Our current implementation of boss bars is based heavily on vanilla. The only two differences are the networking code and the colors / overlays.

In this page, we'll tell you how to use our implementation and we'll give you some examples.
For more examples, check out the vanilla boss bars in the WitherBoss and the EnderDragon classes. Keep in mind you need to use our BossEvent classes instead of the ones used in vanilla.
You can also check out [Skizzik & Co.](https://github.com/Skizzium/Project-Apple) for more examples.

## Basic Usage
You'll need to create a new field in your entity's class that will store your boss bar.
You can define the display name, the color and the overlay. Both the color and the overlay need to use the PL_BossBarColor and the PL_BossBarOverlay enums respectively (This is temporary!). You must also pass your entity.<br>
You can also use the second constructor which accepts a SoundEvent which will be played and looped at your entity's position until it's out of render distance or gets despawned / killed.
```java
private final PL_ServerBossEvent bossBar = new PL_ServerBossEvent(this, this.getDisplayName(), PL_BossEvent.PL_BossBarColor.WHITE, PL_BossEvent.PL_BossBarOverlay.PROGRESS);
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
You can change your boss bar's properties at any time you want.<br>
* To set the bar's name, you'll need use `PL_ServerBossEvent#setName`. This method takes in a Component but I recommend using a TextComponent.
* To set the bar's progress, you need to use `PL_ServerBossEvent#setProgress` and pass it a float value between 0.0F and 1.0F.
* To set the boss music, you need to use `PL_ServerBossEvent#setMusic` and pass it the SoundEvent you want. You can also pass null to stop the music.
* To set the bar's style, you'll need to use `PL_ServerBossEvent#setCustomColor`, `PL_ServerBossEvent#setColor`, `PL_ServerBossEvent#setOverlay`.
* To set the bar's additional features, you'll need to use `PL_ServerBossEvent#setDarkenScreen` and `PL_ServerBossEvent#setCreateWorldFog`. The darken screen darkens the sky when the bar is rendered in. This function is utilized by the Wither.