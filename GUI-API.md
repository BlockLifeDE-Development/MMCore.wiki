## Benutzung

* Erstelle eine neue Klasse, welche `AbstractGUIInventory` extendet.
* Implementiere alle Methoden.
* Füge neue `GUIItem`s in der Methode `AbstractGUIInventory#init(Player)` hinzu.
* Erschaffe eine Instanz der Klasse und rufe `AbstractGUIInventory#openFor(Player)` auf.

## Beispiel

> [Klicke für Video]
> [![](https://i.imgur.com/EjI3ZlP.png)](https://i.imgur.com/4j2Au2k.mp4)

GUI Implementierung:
```java
public class SampleGUI extends AbstractGUIInventory {

  private Material randomMaterial = Material.STONE;

  @Override
  protected Inventory createInventory(final Player player) {
    final int height = player.getLocation().getBlockY();
    final String name = height > 100 ? "Du hebst ab" : "Du bist am Boden";
    return Bukkit.createInventory(null, 3 * 9, name);
  }

  @Override
  protected void init(final Player player) {
    final GUIItem randomTPButton = this.getRandomTPButton();
    final GUIItem randomSoundButton = this.getRandomSoundButton();
    final GUIItem randomCycleButton = this.getRandomCycleButton();

    this.setGUIItem(11, randomTPButton);
    this.setGUIItem(13, randomSoundButton);
    this.setGUIItem(15, randomCycleButton);
  }

  private GUIItem getRandomTPButton() {
    return GUIItem.builder()
        .iconCreator(player -> new ItemBuilder(Material.RESPAWN_ANCHOR)
            .name("§6Random TP")
            .lore()
            .lore("§fHi §e" + player.getName())
            .lore("§fKlicke für einen random TP")
            .build())
        .eventConsumer(event -> {
          final ClickType clickType = event.getClick();
          final HumanEntity entity = event.getWhoClicked();
          final ThreadLocalRandom random = ThreadLocalRandom.current();
          if (clickType == ClickType.LEFT) {
            final double xOff = random.nextDouble(-10, 10);
            final double zOff = random.nextDouble(-10, 10);
            final Location tpLoc = entity.getLocation().add(xOff, 0, zOff);
            entity.teleport(tpLoc);
            entity.sendMessage("§aDu wurdest telportiert.");
          } else {
            entity.sendMessage("§cBitte Linksklick benutzen.");
          }
        }).build();
  }

  private GUIItem getRandomSoundButton() {
    return GUIItem.builder()
        .iconCreator(player -> new ItemBuilder(Material.NOTE_BLOCK)
            .name("§6Random Sound")
            .lore()
            .lore("§fHi §e" + player.getName())
            .lore("§fKlicke für einen random Sound")
            .build())
        .eventConsumer(event -> {
          final ClickType clickType = event.getClick();
          final Player player = (Player) event.getWhoClicked();
          final ThreadLocalRandom random = ThreadLocalRandom.current();
          if (clickType == ClickType.LEFT) {
            final Sound[] sounds = Sound.values();
            player.playSound(player.getLocation(), sounds[random.nextInt(sounds.length)], 1F, 1F);
          } else {
            player.sendMessage("§cBitte Linksklick benutzen.");
          }
        }).build();
  }

  private GUIItem getRandomCycleButton() {
    return GUIItem.builder()
        .iconCreator(player -> new ItemBuilder(this.randomMaterial)
            .name("§6Anderes Material")
            .lore()
            .lore("§fHi §e" + player.getName())
            .lore("§fKlicke für ein anderes Material")
            .build())
        .eventConsumer(event -> {
          final Player player = (Player) event.getWhoClicked();
          final Material[] materials = Material.values();
          final ThreadLocalRandom random = ThreadLocalRandom.current();
          this.randomMaterial = materials[random.nextInt(materials.length)];
          this.update(player);
        }).build();
  }

}
```

GUI Verwendung:
```java
  @EventHandler
  public void onSneak(final PlayerToggleSneakEvent event) {
    if (event.isSneaking()) {
      new SampleGUI().openFor(event.getPlayer());
    }
  }
```

## Zusätzliches
Für stateless, immutable GUIs reicht eine einzige Instanz aus.
An sonsten sollte so wie hier immer eine neue instanz pro Spieler erstellt werden.


Es gibt noch mehr Methoden, welche überschrieben werden dürfen (aber nicht müssen).
```java
  protected void preClose(final InventoryCloseEvent event) {

  }

  protected void preOpen(final InventoryOpenEvent event) {

  }
```

Diese Methoden können für Sonderfälle überschrieben werden, falls eine GUI bewegbare Teile oder ein Inventar hat:
```java
  protected void handlePrimaryInventoryClick(final InventoryClickEvent event) {
    final int slot = event.getSlot();
    final GUIItem guiItem = this.buttonMap.get(slot);
    if (guiItem != null) {
      final Consumer<InventoryClickEvent> eventConsumer = guiItem.getEventConsumer();
      if (eventConsumer != null) {
        eventConsumer.accept(event);
        event.setCancelled(true);
      }
    }
  }

  protected void handleSecondaryInventoryClick(final InventoryClickEvent event) {
    event.setCancelled(true);
  }
```

## Schönere Implementierung

Das oben gezeigte Beispiel hat viele Lambda Expressions verwendet. Das ist generell
nicht sehr sauber, außer die Expressions sind sehr kurz. Deshalb sollten für jede
Implementierun eine eigene Methode geschrieben werden.

```java
public class SampleGUI extends AbstractGUIInventory {

  private Material randomMaterial = Material.STONE;

  @Override
  protected Inventory createInventory(final Player player) {
    final int height = player.getLocation().getBlockY();
    final String name = height > 100 ? "Du hebst ab" : "Du bist am Boden";
    return Bukkit.createInventory(null, 3 * 9, name);
  }

  @Override
  protected void init(final Player player) {
    final GUIItem randomTPButton = this.getRandomTPButton();
    final GUIItem randomSoundButton = this.getRandomSoundButton();
    final GUIItem randomCycleButton = this.getRandomCycleButton();

    this.setGUIItem(11, randomTPButton);
    this.setGUIItem(13, randomSoundButton);
    this.setGUIItem(15, randomCycleButton);
  }


  // Random TP button
  private GUIItem getRandomTPButton() {
    return GUIItem.builder()
        .iconCreator(this::createRandomTPIcon)
        .eventConsumer(this::acceptRandomTpClick)
        .build();
  }

  private ItemStack createRandomTPIcon(final Player player) {
    return new ItemBuilder(Material.RESPAWN_ANCHOR)
        .name("§6Random TP")
        .lore()
        .lore("§fHi §e" + player.getName())
        .lore("§fKlicke für einen random TP")
        .build();
  }

  private void acceptRandomTpClick(final InventoryClickEvent event) {
    final ClickType clickType = event.getClick();
    final HumanEntity entity = event.getWhoClicked();
    final ThreadLocalRandom random = ThreadLocalRandom.current();
    if (clickType == ClickType.LEFT) {
      final double xOff = random.nextDouble(-10, 10);
      final double zOff = random.nextDouble(-10, 10);
      final Location tpLoc = entity.getLocation().add(xOff, 0, zOff);
      entity.teleport(tpLoc);
      entity.sendMessage("§aDu wurdest telportiert.");
    } else {
      entity.sendMessage("§cBitte Linksklick benutzen.");
    }
  }


  // Random sound button
  private GUIItem getRandomSoundButton() {
    // Es kann auch der Constructor verwendet werden.
    return new GUIItem(this::createRandomSoundIcon, this::acceptRandomSoundClick);
  }

  private ItemStack createRandomSoundIcon(final Player player) {
    return new ItemBuilder(Material.NOTE_BLOCK)
        .name("§6Random Sound")
        .lore()
        .lore("§fHi §e" + player.getName())
        .lore("§fKlicke für einen random Sound")
        .build();
  }

  private void acceptRandomSoundClick(final InventoryClickEvent event) {
    final ClickType clickType = event.getClick();
    final Player player = (Player) event.getWhoClicked();
    final ThreadLocalRandom random = ThreadLocalRandom.current();
    if (clickType == ClickType.LEFT) {
      final Sound[] sounds = Sound.values();
      player.playSound(player.getLocation(), sounds[random.nextInt(sounds.length)], 1F, 1F);
    } else {
      player.sendMessage("§cBitte Linksklick benutzen.");
    }
  }


  // Random cycle button
  private GUIItem getRandomCycleButton() {
    return new GUIItem(this::createCycleSoundIcon, this::acceptRandomCycleClick);
  }

  private ItemStack createCycleSoundIcon(final Player player) {
    return new ItemBuilder(this.randomMaterial)
        .name("§6Anderes Material")
        .lore()
        .lore("§fHi §e" + player.getName())
        .lore("§fKlicke für ein anderes Material")
        .build();
  }

  private void acceptRandomCycleClick(final InventoryClickEvent event) {
    final Player player = (Player) event.getWhoClicked();
    final Material[] materials = Material.values();
    final ThreadLocalRandom random = ThreadLocalRandom.current();
    this.randomMaterial = materials[random.nextInt(materials.length)];
    this.update(player);
  }

}
```

Generell sollte jede Funktionalität einen Namen erhalten.
Anonyme Klassen und Methoden sind deshalb oft nicht unbedingt eine saubere Lösung.
Dies wurde hier bereinigt.