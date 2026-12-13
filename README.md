# Ghosty Bingo V1.3
Ein gemeinsames Board, ohne Anmeldung. Firebase Realtime Database und GitHub Pages.

1. Die fünf Webdateien ins Hauptverzeichnis eines öffentlichen GitHub-Repositories `ghosty-bingo` hochladen.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Die bereits veröffentlichten Firebase-Regeln müssen nur den festen geheimen Pfad `boards/<SCHLUESSEL>` zum Lesen und Schreiben freigeben. Niemals den gesamten Datenbankbaum freigeben.
4. `https://BENUTZER.github.io/ghosty-bingo/#key=SCHLUESSEL` öffnen. Das erste Öffnen initialisiert das Board. Beide Spieler verwenden denselben Link.
5. Bearbeiten: Größe, Namen, Farben und Aufgaben festlegen, speichern. Spieler anklicken, Feld anklicken; erneut anklicken entfernt die Markierung. Größenänderung setzt Markierungen zurück.
6. OBS-Link kopieren und als Browserquelle verwenden (1000 x 1000 als Startwert).
7. Zweiten Browser öffnen und Live-Änderungen testen. Nach dem Event Datenbankregeln wieder sperren.

Der Schlüssel ist ein Zugangsschlüssel und gehört nicht ins Repository oder in den Stream. Jeder mit dem Schlüssel hat vollständigen Schreibzugriff, auch wenn er den Overlay-Link benutzt. Keine Authentifizierung. Firebase-Konfiguration ist bereits eingetragen; falls die wiederhergestellte Web-App nicht funktioniert, Konfiguration in Firebase prüfen.

V1.3: große farbige Kreise unter dem Aufgabentext; beide Spieler haben feste Positionen.
