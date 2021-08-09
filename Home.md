# Hier werden alle Module von MMCore erklärt

## Im Projekt verwenden

Folger dem Setup für Entwickler: [[[Link]|Entwickler Setup Guide]]

Zuerst müsst ihr das JitPack repo zu euren Maven dependency repositories hinzufügen:
```xml
    <repositories>
        ... Andere repos
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
```

Danach müsst ihr die dependency für dieses github repo adden:
```xml
    <dependency>
        <groupId>com.github.BlockLifeDE-Development</groupId>
	<artifactId>MMCore</artifactId>
	<version>1.0.0</version>
    </dependency>
```
Die Version sollte der neuste Release sein: [[Zu den releases]](https://github.com/BlockLifeDE-Development/MMCore/releases)
![](https://i.imgur.com/ufEtyGU.png)

## APIs

### Actionbar API [[[Link]|Actionbar API]]
Wird verwendet, um die Actionbar anzupassen

### Anvil GUI [[[Link]|Anvil GUI]]
Wird verwendet, um Input von einem Spieler durch eine Anvil GUI zu bekommen.

### GUI API [[[Link]|GUI API]]
Eine API, um GUIs schnell und performant zu beschreiben.

### Hologram API [[[Link]|Hologram API]]
Wird für Hologramme verwendet.

### Scoreboard API [WIP]
Wird verwendet, um Scoreboards zu gestalten.

### Skin Client [[[Link]|Skin Client]]
Wird verwendet, um dem Spieler beliebige Skins zu geben, ohne einen
anderen Spieler dafür zu benötigen.

### TabList API [[[Link]|TabList API]]
Wird verwendet, damit jeder Spieler eine custom Tablist bekommt.

## Utility

### BukkitTime [WIP]
Wird für präzise Zeitmessung des Ticks verwendet.

### ChatInput [WIP]
Wird verwendet, um eine Chateingabe vom Spieler zu bekommen.

### ItemDisplayCompiler [WIP]
Wird werdendet, damit Items vor dem schicken an den Spieler bestimmte Änderungen
bekommen kann. So kann ein Item für mehrere Spieler unterschiedlich aussehen.

### ItemBuilder [WIP]
Wird verwendet, um schnell neue ItemStacks zu bauen.

### GsonProvider [WIP]
Wird für die Serialisierung mit Gson verwendet. Wichtig für .json files und MongoDB.

### TaskManager [WIP]
Soll für alle Bukkit tasks verwendet werden.

### Msg [WIP]
Diese Klasse soll für alle Nachrichten an den Spieler verwendet werden.

### ACF (Annotation Command Framework) [WIP]
Wird für unsere Commands verwendet.