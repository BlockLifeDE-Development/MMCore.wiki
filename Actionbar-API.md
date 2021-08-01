## Infos
Die Actionbar API teilt die Actionbar in 3 Teile auf.
Jedes dieser Bereiche kann eigene Anzeigen haben, welche automatische Updates bekommt.
So können aufgeteilte dynamische Anzeigen realisiert werden:
![HeatGIF](https://i.imgur.com/5uqxpfh.gif)


## Begriffe/ Klassen

### ActionBarManager
Die Manager Klasse, welche die Spieler spezifischen Daten enthält.
```java
    final ActionBarManager manager = MMCore.getActionBarManager();
```


### ActionBarBoard
Das gesamte board. Also links, mitte und rechts.
![](https://i.imgur.com/vg5UIIz.png)
```java
    UUID playerID = ...;
    final ActionBarManager manager = ...;
    final ActionBarBoard playerBoard = manager.getBoard(playerID);
```


### ActionBarSection
Nur eine Sektion des Boards. Also links, mitte oder rechts.
![](https://i.imgur.com/vTTIsso.png)

```java
    final ActionBarBoard playerBoard = ...;
    final ActionBarSection leftSection = playerBoard.getSection(Section.LEFT);
    final ActionBarSection midSection = playerBoard.getSection(Section.MIDDLE);
    final ActionBarSection rightSection = playerBoard.getSection(Section.RIGHT);
```