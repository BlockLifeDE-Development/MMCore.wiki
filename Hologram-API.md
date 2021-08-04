## Infos

Hologramme werden nicht automatisch gespeichert.
Wenn ihr persistente Hologramme erstellen wollt, dann müsst ihr diese
selbst persistieren.

## Statische Hologramme

> ![](https://i.imgur.com/haXvWNJ.png)
```java
  private void createMultiLineHologram(final Location location) {
    final HologramManager manager = MMCore.getHologramManager();
    final AbstractHologram hologram = manager.createHologram(location);
    hologram.appendTextLine("§eInfos");
    hologram.appendTextLine("§fKein Rennen auf dem Gang");
    hologram.appendTextLine("§fKein Schubsen");
    hologram.appendTextLine("§fHände Waschen");
  }
```

## Bewegliche Hologramme (Automatisch)

> ![](https://media1.giphy.com/media/Aw60z1nd2UFeatO0Ia/giphy.gif?cid=790b761127e62a037794a63a9070cf40ade29392e951ce91&rid=giphy.gif&ct=g)
```java
  @EventHandler
  public void onInteract(final EntityDamageByEntityEvent event) {
    final HologramManager manager = MMCore.getHologramManager();
    final Location holoLoc = event.getEntity().getLocation().add(0, 0.5, 0);
    final Vector velocity = new Vector(0, 0.1, 0);
    final int ticksAlive = 40;
    final MovingHologram movingHologram = manager.createMovingHologram(holoLoc, velocity, ticksAlive);
    final AbstractHologram hologram = movingHologram.getHologram();
    hologram.appendTextLine("§e" + event.getDamage());
  }
```

## Dynamische Hologramme