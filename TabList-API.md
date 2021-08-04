## Infos

Jeder Spieler kann eine eigene TabList haben. Evtl kann er sogar mehrere haben und zwischen
ihnen hin und her wechseln.
Jeder Eintrag in dieser TabList kann einen Namen haben und sogar einen Skin von unserem SkinClient bekommen.
## Statische TabList

> ![](https://i.imgur.com/zIvdmBZ.png)
```java
public class CoolTabList extends AbstractTabList {

  @Override
  protected void init() {
    this.setHeader("§eWilkommen");
    this.setFooter("§9Das sind\n§9Mehrere Zeilen");
    for (int i = 0; i < 10; i++) {
      final TabLine line = new TabLine(i, "§eIndex: §f" + i);
      this.addLine(line);
    }
  }

}
```
```java
  private final CoolTabList coolTabList = new CoolTabList();

  @EventHandler
  public void onJoint(final PlayerJoinEvent event) {
    final TabListManager manager = MMCore.getTabListManager();
    final TabView view = manager.getView(event.getPlayer());
    view.setAndUpdate(this.coolTabList);
  }
```

## Dynamische TabList

Hier bekommt jeder Spieler seine eigene TabList. Normalerweise sollte diese nicht
mit einem Task geupdated werden sonder nur bei bestimmten Events.

> ![ERROR?](https://media0.giphy.com/media/IwEzf4ZDUyuaviyrmY/giphy.gif?cid=790b76118fa1bfb5c392f5223b59710c975abe8f7fb40617&rid=giphy.gif&ct=g)

```java
public class DynamicTabList extends AbstractTabList {

  private final Player player;

  public DynamicTabList(final Player player) {
    this.player = player;
  }

  @Override
  public void init() {
    this.setHeader("§eWillkommen §f" + this.player.getName());
    this.setFooter("§6Spieler Online: §f" + Bukkit.getOnlinePlayers().size() + "/" + Bukkit.getServer().getMaxPlayers());
    for (int i = 0; i < 10; i++) {
      final TabLine line = new TabLine(i, "§eIndex: §f" + i);
      this.addLine(line);
    }
  }

  public void update() {
    final Location location = this.player.getLocation();
    final int x = location.getBlockX();
    final int y = location.getBlockY();
    final int z = location.getBlockZ();
    final String header = "§eWillkommen §f" + this.player.getName() + "\n§e[§fx: " + x + " §e|§f y: " + y + " §e|§f z: " + z + "§e]";
    final String footer = "§6Spieler Online: §f" + Bukkit.getOnlinePlayers().size() + "/" + Bukkit.getServer().getMaxPlayers();
    this.updateAndSendHeaderFooter(header, footer);
    this.updateDisplay(0, "§6x: §f" + x);
    this.updateDisplay(1, "§6y: §f" + y);
    this.updateDisplay(2, "§6z: §f" + z);
    this.updateDisplay(3, "§6HP: §f" + (int) (this.player.getHealth() * 10) / 10D);
    this.updateDisplay(4, "§6Essen: §f" + this.player.getFoodLevel());
    this.updateDisplay(5, "§6GameMode: §f" + this.player.getGameMode());
  }

}
```
```java
  @EventHandler
  public void onJoint(final PlayerJoinEvent event) {
    final DynamicTabList dynamicTabList = new DynamicTabList(event.getPlayer());
    final TabListManager manager = MMCore.getTabListManager();
    final TabView view = manager.getView(event.getPlayer());
    view.setAndUpdate(dynamicTabList);
    TaskManager.getInstance().runTaskTimer(dynamicTabList::update, 1, 1);
  }
```