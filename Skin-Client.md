## Infos
Mit diesem Skin client können Skins auf die oder von der Website [https://mineskin.org/](https://mineskin.org/) geladen werden.
Das ermöglicht es uns eigene Skins zu painten und den Spielern eine Auswahl zu geben.
> ![](https://i.imgur.com/dB7ZJa7.png)
Wir werden die Skins später natürlich nicht per Hand sonder per API hochladen.

## Beispiel für simple Skins mit download

> ![](https://media0.giphy.com/media/Usn6sJAwV3vsamRqOR/giphy.gif?cid=790b761105d86d8357199830496f3bce421ddf4b2b5e5540&rid=giphy.gif&ct=g)

```java
  private void changePlayerSkin(final Player player) {
    final PlayerSkinManager playerSkinManager = MMCore.getPlayerSkinManager();
    playerSkinManager.requestSkin(653346912, new ConsumingCallback(playerSkinManager, skin -> this.applySkinSync(player, skin)));
  }

  private void applySkinSync(final Player player, final Skin skin) {
    TaskManager.getInstance().runBukkitSync(() -> {
      final PlayerProfile profile = player.getPlayerProfile();
      profile.removeProperty("textures");
      profile.setProperty(new ProfileProperty("textures", skin.data.texture.value, skin.data.texture.signature));
      player.setPlayerProfile(profile);
      player.spigot().respawn();
    });
  }
```

Diese API wird aber sehr wahrscheinlich nicht direkt von uns benutzt sondern über eine Abstraktionsebene
mit Skin enums, so dass unser code dann wie folgt aussieht:
```java
    PlayerSkin playerSkin = PlayerSkin.GANGSTER_1;
    playerSkin.applyTo(player);
```
> ![](https://i.imgur.com/zUY6j4d.png)