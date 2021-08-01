## Infos
Die Actionbar API teilt die Actionbar in 3 Teile auf.
Jedes dieser Bereiche kann eigene Anzeigen haben, welche automatische Updates bekommt.
So können aufgeteilte dynamische Anzeigen realisiert werden:
> ![HeatGIF](https://i.imgur.com/5uqxpfh.gif)


## Begriffe/ Klassen

### ActionBarManager
Die Manager Klasse, welche die Spieler spezifischen Daten enthält.
```java
final ActionBarManager manager = MMCore.getActionBarManager();
```


### ActionBarBoard
Das gesamte board. Also links, mitte und rechts.
> ![](https://i.imgur.com/vg5UIIz.png)
```java
final UUID playerID = ...;
final ActionBarManager manager = ...;
final ActionBarBoard playerBoard = manager.getBoard(playerID);
```


### ActionBarSection
Nur eine Sektion des Boards. Also links, mitte oder rechts.
> ![](https://i.imgur.com/vTTIsso.png)

```java
final ActionBarBoard playerBoard = ...;
final ActionBarSection leftSection = playerBoard.getSection(Section.LEFT);
final ActionBarSection midSection = playerBoard.getSection(Section.MIDDLE);
final ActionBarSection rightSection = playerBoard.getSection(Section.RIGHT);
```

### ActionLine
Eine ActionLine kann in eine ActionBarSection eingetragen werden.
Jede Section kann sehr viele ActionLines haben. Jedoch wird immer nur diejenige mit der
höchsten Priorität angezeigt.
> ![](https://i.imgur.com/OyltVT5.gif)
```java
  @EventHandler
  public void onJoin(final PlayerJoinEvent event) {
    final UUID playerID = event.getPlayer().getUniqueId();
    final ActionBarManager manager = MMCore.getActionBarManager();
    final ActionBarBoard playerBoard = manager.getBoard(playerID);
    final ActionBarSection midSection = playerBoard.getSection(Section.MIDDLE);

    final String info = "§eIch bin eine Info.";
    final String tempInfo = "§cIch bin hier für §e2 Sekunden.";

    final ActionLine simpleLine = new ActionLine(ActionLine.HIGH_PRIORITY, info);
    final ActionLine simpleLineTemp = new ActionLine(ActionLine.VERY_HIGH_PRIORITY, tempInfo);

    midSection.addLayer(simpleLine);
    midSection.addTempLayer(40, simpleLineTemp);
  }
```

Die Priorität ist ein Integer. Deswegen kannst du zum Beispiel die Priorität `HIGH_PRIORITY` überlagern
mit einer Priorität von `HIGH_PRIORITY - 1`


Hier nochmal ein ausführliches Beispiel:
> [Klicken für Video]
> [![IMAGE ALT TEXT HERE](https://i.imgur.com/PWL17Gu.png)](https://i.imgur.com/ic2MDP7.mp4)
```java
  @EventHandler
  public void onJoin(final PlayerJoinEvent event) {
    final UUID playerID = event.getPlayer().getUniqueId();
    final ActionBarManager manager = MMCore.getActionBarManager();
    final ActionBarBoard playerBoard = manager.getBoard(playerID);
    final ActionBarSection leftSection = playerBoard.getSection(Section.LEFT);
    final ActionBarSection midSection = playerBoard.getSection(Section.MIDDLE);
    final ActionBarSection rightSection = playerBoard.getSection(Section.RIGHT);

    // Das ist eine Variante
    final Supplier<String> hpSupplier = () -> "§eDeine HP: §f" + Bukkit.getPlayer(playerID).getHealth();
    final ActionLine hpLine = midSection.addLayer(ActionLine.MID_PRIORITY, hpSupplier);
    midSection.addLayer(hpLine);

    // Das ist nich ein Variante (nicht so schön)
    rightSection.addLayer(new ActionLine(ActionLine.MID_PRIORITY, () -> "§eDeine Essen: §f" + Bukkit.getPlayer(playerID).getFoodLevel()));

    // Das ist eine schöne Variante
    leftSection.addLayer(new ActionLine(ActionLine.MID_PRIORITY, () -> this.getViewableExp(playerID)));
  }

  private String getViewableExp(final UUID playerID) {
    final Player player = Bukkit.getPlayer(playerID);
    if (player == null) {
      return "";
    }
    return "§eDeine Exp: §f" + player.getTotalExperience();
  }
```

Die Anzeige hat aus Performance Gründen eine zeitliche Auflösung von 10 Ticks (0.5 Sekunden).
Es gibt für bestimmte Anlässe auch die Möglichkeit eine höhere Präzision für einzelne ActionLines
zu bestimmen. Dies ist aber selten notwendig.