## Infos

Jeder Spieler kann eine eigene TabList haben. Evtl kann er sogar mehrere haben und zwischen
ihnen hin und her wechseln.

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