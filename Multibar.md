Multibar is a new type of Boss Bar introduced in 1.0.0 Beta #5.
It was added mainly to be utilized by the Friendly Skizzik and by other Multi-Part entities but it will be expanded soon enough.<br>
Multibar is a Boss Bar with additional small bars below it called Minibars. It's useful when you have an entity with multiple parts that you want to get damaged separately.<br>
The Minibars all have independent values from the main bar and each other. They can be differently colored with different progress.

## Usage
To turn a Boss Bar into a Multibar you can simply use the `addMinibar` boss event property or the addMinibar method in PL_ServerBossEvent and pass a new instance of ServerMinibar.
The Minibar on it's own takes in an entity and `Minibar.MinibarProperties`. The available properties are: `color` (HEX), `color` (`PL_BossEvent_PL_BossEventBarColor`). Same rendering rules as normal `BossEvent`s apply.<br>
Here's an example:
```java
private final PL_ServerBossEvent bossBar = new PL_ServerBossEvent(this, this.getDisplayName(), new PL_BossEvent.BossEventProperties().customColor(0xFFC0CB).addMinibar(new ServerMinibar(this, new Minibar.MinibarProperties().color(PL_BossEvent.PL_BossBarColor.PINK).addMinibar(new ServerMinibar(this, new Minibar.MinibarProperties().color(PL_BossEvent.PL_BossBarColor.PINK).addMinibar(new ServerMinibar(this, new Minibar.MinibarProperties().color(PL_BossEvent.PL_BossBarColor.PINK).addMinibar(new ServerMinibar(this, new Minibar.MinibarProperties().color(PL_BossEvent.PL_BossBarColor.PINK).addMinibar(new ServerMinibar(this, new Minibar.MinibarProperties().color(PL_BossEvent.PL_BossBarColor.PINK));
```
The example above makes a new pink-ish boss bar with 5 pre-set pink Minibars.
You can also save these to an array or something and apply them in your constructor with a loop.<br>

You'll also need to manually update the value in a similar fashion to the normal `BossEvent`s.<br>
The example below will loop trough your Minibars and set their progress to the entity's health divided by it's max health (just like the normal bar).
```java
this.bossBar.getMinibars().forEach((bar) -> bar.setProgress(this.getHealth() / this.getMaxHealth()));
```