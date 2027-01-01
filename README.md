# Adjutant · v1.7.0

**Windows 10 und 11 · x64** · [Setup herunterladen](https://github.com/UnlegitDr3ihorn/Adjutant/raw/refs/tags/v1.7.0/Adjutant-Setup-1.7.0.exe) · [Als ZIP laden](https://github.com/UnlegitDr3ihorn/Adjutant/archive/refs/tags/v1.7.0.zip) · [Fehler melden](https://github.com/UnlegitDr3ihorn/Adjutant/issues/new/choose)

## Installieren oder aktualisieren

1. Starte **Adjutant-Setup-1.7.0.exe** mit deinem üblichen Windows-Konto. Bei einem Update ist keine vorherige Deinstallation nötig.
2. Läuft Adjutant noch, fragt das Setup und beendet es für dich. Laufende Timer gehen danach weiter.
3. Öffne Adjutant im Startmenü. **Strg+J** öffnet die Leiste, **F2** die Zentrale. Mit `hilfe` siehst du die Befehle, `handbuch` erklärt sie mit Beispielen zum Anklicken.
4. Hol dir deine Mods. Installiert ist erst einmal nur der Kern. Discord, Spotify, Timer, Protokolle und alles andere suchst du dir in der Zentrale im **Marketplace** aus, einzeln oder als fertige Sammlung. Themes gibt es dort auch. [Alles, was es gibt](https://github.com/UnlegitDr3ihorn/Adjutant/tree/main/markt)
5. Verbinde Discord und Spotify. Beide geben jedem kostenlos eine eigene ID. Tippe `discord` oder `spotify` in die Leiste: Adjutant zeigt Schritt für Schritt, wie du sie bekommst, in etwa zwei Minuten. Für Discord muss die Desktop-App laufen, für Spotify brauchst du Premium.

**Die nächste Version** holst du dann mit `update` in der Leiste. Adjutant lädt sie nach einem Klick, prüft sie und startet neu.

**Von einer Version bis 1.0.0?** Dort war noch alles fest eingebaut. Nach dem Update steht auf der Startseite „Deine bisherigen Mods“: Ein Klick holt alles zurück. Einstellungen, Anmeldungen, Protokolle und Verlauf bleiben, wie sie sind.

**Vorher JARVIS?** Bis 1.0.0 hieß das Programm JARVIS. Das Setup ersetzt es. Beim ersten Start zieht der Datenordner von `%LOCALAPPDATA%\jarvis` in den neuen um. Eigene Verknüpfungen und angeheftete Symbole legst du danach einmal neu an.

Eine alte, manuell entpackte Kopie bleibt an ihrem bisherigen Ort. Nach der Umstellung nur die neue Installation verwenden.

Der Installer ist nicht digital signiert. Windows kann deshalb vor einem unbekannten Herausgeber warnen. Vergleiche dann zuerst die Prüfsumme unten. Stimmt sie, geht es mit **Weitere Informationen → Trotzdem ausführen** weiter. Bei unklarer Herkunft bitte nicht starten.

## Eigene Daten

Für die lokalen Funktionen brauchst du keine Anmeldung und nirgends BetterDiscord. Nach deinem Passwort oder einem „Client Secret“ fragt Adjutant nie. Die App schützt die Anmeldedateien beim ersten Start im Windows-Profil. Der Datenordner `%LOCALAPPDATA%\Adjutant` bleibt bei Updates und beim Deinstallieren erhalten. Auf einem neuen Gerät ist eine neue Anmeldung nötig.

## Fehler melden

Probleme oder Abstürze kannst du direkt unter [Fehler melden](https://github.com/UnlegitDr3ihorn/Adjutant/issues/new/choose) eintragen:

- **Diagnosebericht:** In der Zentrale unter **Einstellungen** oder in der Leiste mit `diagnose kopieren` (ohne Tokens, Namen oder Pfade).
- **Laufzeit-Log:** Unter `%LOCALAPPDATA%\Adjutant\adjutant.log` (bzw. **Steuerung → Log**, Tray-Menü → **Logdatei öffnen** oder `log` in der Leiste). Vor dem Einfügen bitte prüfen, dass keine privaten Angaben enthalten sind.

## Datei überprüfen

SHA-256 von `Adjutant-Setup-1.7.0.exe`

```text
823cb0844faa918a3bf0c7f87da8151369d29ec5e5dd1f16d0c755285cf3dcd8
```

Für den Vergleich in PowerShell im Downloadordner `Get-FileHash .\Adjutant-Setup-1.7.0.exe` ausführen. Die Prüfsumme erkennt eine veränderte Datei beim Vergleich. Sie ersetzt keine Signatur.
