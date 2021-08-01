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