# Boss Bars
Everyone knows about them, they're something standard and very important in a boss fight.
Our current implementation of boss bars is based heavily on vanilla. The only two differences are the networking code and the colors / overlays.

In this page, we'll tell you how to use our implementation and we'll give you some examples.
For more examples, check out the vanilla boss bars in the WitherBoss and the EnderDragon classes. Keep in mind you need to use our BossEvent classes instead of the ones used in vanilla.
You can also check out [Skizzik & Co.](https://github.com/Skizzium/Project-Apple) for more examples.

## Basic Usage
You'll need to create a new field in your entity's class that will be basically where you store your boss bar.
You can define the display name, the color and the overlay. Both the color and the overlay need to use the PL_BossBarColor and the PL_BossBarOverlay enums respectively. (This is temporary!)
```java
private final PL_ServerBossEvent bossBar = new PL_ServerBossEvent(this.getDisplayName(), PL_BossEvent.PL_BossBarColor.WHITE, PL_BossEvent.PL_BossBarOverlay.PROGRESS);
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

## Changing the properties
You can change your boss bar's properties at any time you want.<br>
To set the bar's name, you'll need use `PL_ServerBossEvent#setName`. This method takes in a Component but I recommend using a TextComponent.<br>
To set the bar's style, you'll need to use `PL_ServerBossEvent#setColor`, `PL_ServerBossEvent#setOverlay`. Both of these take in their respectable enums as mentioned earlier.<br>
To set the bar's additional features, you'll need to use `PL_ServerBossEvent#setDarkenScreen` and `PL_ServerBossEvent#setCreateWorldFog`. The darken screen darkens the sky when the bar is rendered in. This function is utilized by the Wither.<br>

And finally, to set the bar's progress, you need to use `PL_ServerBossEvent#setProgress` and pass it a float value between 0.0F and 1.0F. You can calculate the progress by dividing your boss's current health by it's max health.
```java
this.bossBar.setProgress(this.getHealth() / this.getMaxHealth());
```