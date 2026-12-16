# Ghosty Bingo

Ghosty Bingo ist ein anpassbares Multiplayer-Bingo für Counter-Strike, Community-Events und Livestreams. Spieler können individuelle Herausforderungen abschließen, ihren Fortschritt verfolgen und gemeinsam ein Bingo erreichen.

Die Anwendung läuft direkt im Browser mit HTML, CSS und JavaScript. Firebase, ein eigener Server, ein Benutzerkonto oder eine Installation sind nicht erforderlich.

## Funktionen

- Frei einstellbare Spielfeldgröße, Aufgaben, Spielernamen und Spielerfarben.
- Unterstützung für bis zu acht Spieler.
- Einzel-Bingo und gemeinschaftliches Team-Bingo über Reihen, Spalten und Diagonalen.
- Animierte goldene Leuchtränder mit einem helleren Effekt für gemischte Team-Bingos.
- Unabhängig aktivierbare und deaktivierbare Bingo-Animationen.
- Optionale Zähler pro Spielfeld mit individuellen Zielwerten und separatem Fortschritt für jeden Spieler.
- Automatische farbige Kreise beim Erreichen des Zielwerts.
- Dauerhaft gespeicherter Aufgabenpool mit Erfolgshistorie und Spielerstatistiken.
- Zufallsmodus mit Aufgabenfiltern, Vermeidung doppelter Aufgaben und fixierbaren Spielfeldern.
- Spielverlauf sowie Import und Export von JSON-Sicherungen.
- Separate Overlay-Ansicht für Livestreams ohne Bedienelemente.

## Spielanleitung

1. Webseite öffnen und über die Spielfeldbearbeitung Größe, Spieler und Aufgaben festlegen.
2. Einen Spieler auswählen, bevor ein Feld angeklickt wird.
3. Bei normalen Aufgaben wird die Markierung per Linksklick gesetzt oder entfernt.
4. Bei Aufgaben mit Zähler erhöht ein Linksklick den Fortschritt um eins. Ein Rechtsklick verringert ihn um eins. Sobald der Zielwert erreicht ist, erscheint automatisch ein farbiger Kreis.
5. Eine vollständige Reihe, Spalte oder Diagonale ergibt ein Einzel-Bingo oder ein gemeinschaftliches Team-Bingo.

Zähler sind standardmäßig deaktiviert. Sie können in den Einstellungen jedes einzelnen Feldes aktiviert und mit einem individuellen Zielwert versehen werden.

## Einstellungen

| Bereich | Beschreibung |
| --- | --- |
| Allgemein | Spielfeldgröße, Spieler, Aufgaben, Zähler und fixierte Felder konfigurieren. |
| Effekte | Animationen für Einzel- und Team-Bingos ein- oder ausschalten. |
| Statistiken | Individuell, gemeinsam und von allen Spielern abgeschlossene Aufgaben anzeigen. |
| Aufgabenpool | Aufgaben speichern und nach ihrem Erfolgsstatus filtern. |
| Zufallsmodus | Ein neues Spielfeld aus gespeicherten Aufgaben erstellen und fixierte Felder beibehalten. |
| Verlauf und Sicherung | Vergangene Spielrunden ansehen und gespeicherte Daten exportieren oder importieren. |

Der Aufgabenstatus richtet sich nach den aktiven Spielern:

- **Neu (New):** Noch kein Spieler hat die Aufgabe abgeschlossen.
- **Teilweise abgeschlossen (Someone passed):** Mindestens ein Spieler, aber noch nicht alle, haben die Aufgabe abgeschlossen.
- **Abgeschlossen (Accomplished):** Alle aktiven Spieler haben die Aufgabe abgeschlossen.

## GitHub Pages

Die Webseite kann kostenlos über GitHub Pages bereitgestellt werden. Dazu die Dateien `index.html`, `overlay.html`, `app.js`, `model.js` und `style.css` in das Hauptverzeichnis des GitHub-Repositories hochladen. Anschließend unter **Settings → Pages** den gewünschten Branch und das Hauptverzeichnis (`/ (root)`) für die Veröffentlichung auswählen.

## Streaming-Overlay

Über den OBS-Overlay-Link der Webseite lässt sich das Spielfeld ohne Bearbeitungselemente im Livestream anzeigen. Die Steuerungsseite und das Overlay übernehmen Änderungen, wenn beide denselben Browserspeicher verwenden. Falls OBS einen separaten Browserspeicher verwendet, kann der Overlay-Tab stattdessen per Fensteraufnahme eingebunden werden.

## Datenspeicherung und Sicherung

Spielstand, Aufgabenpool, Einstellungen und Spielverlauf werden lokal im Browser gespeichert. Beim Zurücksetzen des Fortschritts oder beim Erstellen eines neuen Spielfeldes im Zufallsmodus werden die bisherigen Ergebnisse archiviert, ohne den Aufgabenpool zu löschen.

Für den Zugriff auf gespeicherte Daten müssen dieselbe Webseitenadresse, derselbe URL-Hash und dasselbe Browserprofil verwendet werden. Regelmäßige JSON-Sicherungen werden empfohlen, insbesondere vor dem Löschen von Browserdaten oder einem Gerätewechsel. Beim Import einer Sicherung werden die aktuellen lokalen Daten nach einer Bestätigung ersetzt.

Eine automatische Live-Synchronisierung zwischen verschiedenen Geräten oder getrennten Browserspeichern ist ohne einen zusätzlichen Synchronisierungsdienst nicht möglich.

### Spieleranzeige
Bei drei bis acht Spielern werden Kreise und Zähler auf zwei Reihen verteilt. Eine unvollständige zweite Reihe wird zentriert. Dies gilt auch für das OBS-Overlay.
