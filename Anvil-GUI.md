## Verwendung

Öffnet ein Anvil, um Eingaben von einem Spieler zu bekommen

### Beispiel 1

> ![](https://i.imgur.com/OooWeWJ.gif)

Hier sieht man, wie eine Anvil GUI geöffnet wird, um Input von einem
Spieler zu bekommen. Dabei kann man auf das klicken von jedem Slot reagieren
und sogar verhindern, dass die GUI ohne Eingabe geschlossen wird.



### Beispiel 2

> [Klicke für Video]
> [![](https://i.imgur.com/NHRP0iQ.png)](https://i.imgur.com/Au8SByu.mp4)

```java
  @EventHandler
  public void onJoin(final PlayerToggleSneakEvent event) {
    if (event.isSneaking()) {
      final Player player = event.getPlayer();
      final Consumer<String> inputConsumer = input -> {
        if (input.equalsIgnoreCase("ja")) {
          player.sendMessage("Ok. Danke.");
        } else if (input.equalsIgnoreCase("nein")) {
          player.sendMessage("Dann halt nicht.");
        } else {
          player.sendMessage("Keine gültige Eingabe. Schreibe ja oder nein.");
        }
      };

      this.openConfirmGUI(player, inputConsumer);
    }
  }

  private void openConfirmGUI(final Player target, final Consumer<String> inputConsumer) {
    new AnvilGUI.Builder()
        .itemLeft(new ItemStack(Material.STONE))
        .title("§cBist du dir sicher?")
        .text("Ja oder Nein")
        .onComplete((player, input) -> {
          inputConsumer.accept(input);
          return Response.close();
        }).open(target);
  }
```