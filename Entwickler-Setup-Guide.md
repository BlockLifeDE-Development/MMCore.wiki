## Paper installieren

1) Gehe auf [https://papermc.io/downloads#Paper-1.17](https://papermc.io/downloads#Paper-1.17) und lade dir die neuste paper jar herunter.
2) Erstelle einen Ordner und nenne ihn ``Paper_1.17.1``
3) Kopiere die jar in diesen Ordner und benenne sie um in ``paperclip.jar``.
4) Schreibe ein batch File ``start.bat`` mit folgendem Inhalt:
```bat
@ECHO OFF

SET jvmMemory=3G

java -Xms%jvmMemory% -Xmx%jvmMemory% --add-opens java.base/java.util=ALL-UNNAMED -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -jar paperclip.jar nogui
PAUSE
```
Du kannst jvmMemory anpassen aber es sollte mindestens 1500M - 2000M sein.

5) Starte die batch Datei und lasse den Server starten
6) Connecte mit Minecraft auf ``localhost``, um zu validieren, dass alles funktionier.
7) Gehe auf [https://github.com/dmulloy2/ProtocolLib/releases](https://github.com/dmulloy2/ProtocolLib/releases) und downloade die neuste jar
8) Kopiere ProtocolLib in deinen plugins Ordner

## Tools installieren
### Docker Desktop installieren

Docker könnt ihr euch vorstellen wie kleine virtuelle Maschinen, auf denen nur Linux und ein Programm läuft.
Jeder Docker hat sein eigenes Betriebssystem und ist komplett von der Außenwelt abgekapselt.

1) Gehe auf [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) und downloade den windows installer.
2) Installiere Docker Desktop (Stelle sicher, dass auch die WSL2 components für Windows installiert werden)
Du solltest jetzt folgende Ansicht haben:
![](https://i.imgur.com/LtCqknN.png)

### Redis starten

Redis ist einen In-Mempory Datenbank, welche quasi als Map<Key, Value> verwendet wird. Wir benutzen sie als cache.

1) Öffne Powershell
2) Gib `docker run --name RedisDB -p 6379:6379 -d redis` ein und warte bis redis in Docker gestartet wurde.

### MongoDB starten

MongoDB ist eine Document Datanbank, in der Objecte im Bson Format gespeichert werden. (Quasi Json)

1) Öffne Powershell
2) Gib `docker run -d --name MongoDB -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=pw123 mongo` ein und warte bis redis in Docker gestartet wurde.

Du solltest jetzt beide Docker gestartet haben:
![](https://i.imgur.com/kFK7faI.png)

Auf der rechten Seite kannst du die Container stoppen, neu starten oder in ihre Konsole schauen.

### MongoDB Compass installieren
1) Gehe auf [https://www.mongodb.com/try/download/compass](https://www.mongodb.com/try/download/compass) und lade dier auf der rechten Seite die .exe Version herunter
![](https://i.imgur.com/pB90p7K.png)
2) Installiere die app
3) Starte eine Connection mit (Keine Änderungen):
`mongodb://admin:pw123@localhost:27017/?authSource=admin&readPreference=primary&appname=MongoDB%20Compass%20Community&ssl=false`

Jetzt solltest du mit deiner Datenbank im Docker verbunden sein. Denke daran, dass nur reloaden musst, um die neusten Daten zu sehen.
![](https://i.imgur.com/v5QLoTI.png)

### MMCore installieren
1) Gehe auf [https://github.com/BlockLifeDE-Development/MMCore/releases](https://github.com/BlockLifeDE-Development/MMCore/releases) und lade die neuste jar herunter.
2) Kopiere diese jar in deinen plugins Ordner
3) Starte den Server einmal, um zu sehen, dass alles geklappt hat
4) Lade MongoDB Compass neu, um zu sehen, ob die BlockLife Collection erstellt wurde

Jetzt hast du alles, um lokal deine Plugins zu testen :D