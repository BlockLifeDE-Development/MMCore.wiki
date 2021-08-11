## Einführung
Um sogenannte 'strong consistency' zu gewährleisten, baut unser Server auf einer relativ komlexen Struktur auf.
Im groben: Jeder Server holt seine Daten aus einem Redis Cache. Wenn diese Daten nicht im cache gefunden werden, lädt
er die Daten aus einer MongoDB. Das wird als read-through bezeichnet. Wenn jetzt daten in den cache geworfen werden,
dann wartet dieser N Sekunden und schreibt dann alle Daten (in einem Batch) in die MonoDB. Das wird als write-behind bezeichnet.

## Server Daten
Server Daten sind Daten, die jeder Server für sich selbst speichern kann. Hier werden zum Beispiel Regionen gespeichert.
Hier ist ein Beispiel wie diese Daten verwendet werden können.