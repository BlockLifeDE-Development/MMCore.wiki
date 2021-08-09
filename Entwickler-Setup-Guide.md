## Paper installieren

1) Gehe auf [https://papermc.io/downloads#Paper-1.17](https://papermc.io/downloads#Paper-1.17) und lade dir die neuste paper jar herunter.
2) Erstelle einen Ordner und nenne ihn ``Paper_1.17.1``
3) Kopiere die jar in diesen Ordner und benenne sie um in ``paperclip.jar``.
4) Schreibe ein batch File ``start.bat`` mit folgendem Inhalt:
```bat
@echo off

SET jvmMemory=3G

java -Xms%jvmMemory% -Xmx%jvmMemory% --add-opens java.base/java.util=ALL-UNNAMED -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -jar paperclip.jar nogui
pause
```
Du kannst jvmMemory anpassen aber es sollte mindestens 1500M - 2000M sein.

5) Starte die batch Datei lasse den Server starten
6) Connecte mit Minecraft auf ``localhost``, um zu validieren, dass alles funktionier.