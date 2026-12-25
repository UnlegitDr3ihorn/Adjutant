# Adjutant · v1.2.1

**Windows 10 und 11 · x64** · [Setup herunterladen](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/raw/refs/tags/v1.2.1/Adjutant-Setup-1.2.1.exe) · [Als ZIP laden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/archive/refs/tags/v1.2.1.zip) · [Fehler melden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/issues/new/choose)

## Installieren oder aktualisieren

1. Beende eine laufende Version über ihr Symbol neben der Windows-Uhr. Offene Timer enden dabei.
2. Starte **Adjutant-Setup-1.2.1.exe** mit deinem üblichen Windows-Konto. Bei einem Update ist keine vorherige Deinstallation nötig.
3. Öffne Adjutant im Startmenü. **Strg+J** öffnet die Leiste, **F2** die Zentrale. Mit `hilfe` siehst du die Befehle.
4. Hol dir deine Mods. Installiert ist erst einmal nur der Kern. Discord, Spotify, Timer, Protokolle und alles andere suchst du dir in der Zentrale im **Marketplace** aus, einzeln oder als fertige Sammlung. Themes gibt es dort auch. [Alles, was es gibt](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/tree/main/markt)

**Von einer Version bis 1.0.0?** Dort war noch alles fest eingebaut. Nach dem Update steht auf der Startseite „Deine bisherigen Mods“: Ein Klick holt alles zurück. Einstellungen, Anmeldungen, Protokolle und Verlauf bleiben, wie sie sind.

**Vorher JARVIS?** Bis 1.0.0 hieß das Programm JARVIS. Das Setup ersetzt es. Beim ersten Start zieht der Datenordner von `%LOCALAPPDATA%\jarvis` in den neuen um. Eigene Verknüpfungen und angeheftete Symbole legst du danach einmal neu an.

Eine alte, manuell entpackte Kopie bleibt an ihrem bisherigen Ort. Nach der Umstellung nur die neue Installation verwenden.

Der Installer ist nicht digital signiert. Windows kann deshalb vor einem unbekannten Herausgeber warnen. Vergleiche dann zuerst die Prüfsumme unten. Stimmt sie, geht es mit **Weitere Informationen → Trotzdem ausführen** weiter. Bei unklarer Herkunft bitte nicht starten.

## Eigene Daten

Für die lokalen Funktionen brauchst du weder Phoenix noch BetterDiscord. Die Online-Funktionen brauchen deine eigenen Anmeldungen und die jeweilige Freigabe. Die App schützt die Anmeldedateien beim ersten Start im Windows-Profil. Der Datenordner `%LOCALAPPDATA%\Adjutant` bleibt bei Updates und beim Deinstallieren erhalten. Auf einem neuen Gerät ist eine neue Anmeldung nötig.

## Fehler melden

Probleme oder Abstürze kannst du direkt unter [Fehler melden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/issues/new/choose) eintragen:

- **Diagnosebericht:** In der Zentrale unter **Steuerung → Diagnose** oder in der Leiste mit `diagnose kopieren` (ohne Tokens, Namen oder Pfade).
- **Laufzeit-Log:** Unter `%LOCALAPPDATA%\Adjutant\adjutant.log` (bzw. **Steuerung → Log**, Tray-Menü → **Logdatei öffnen** oder `log` in der Leiste). Vor dem Einfügen bitte prüfen, dass keine privaten Angaben enthalten sind.

## Datei überprüfen

SHA-256 von `Adjutant-Setup-1.2.1.exe`

```text
4371d96c636907fd30c43993b2603d6eb999e2c044106eb73a07c11ab2cee286
```

Für den Vergleich in PowerShell im Downloadordner `Get-FileHash .\Adjutant-Setup-1.2.1.exe` ausführen. Die Prüfsumme erkennt eine veränderte Datei beim Vergleich. Sie ersetzt keine Signatur.
