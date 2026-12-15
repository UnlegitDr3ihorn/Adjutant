# JARVIS · v0.4.0

**Windows 10 und 11 · x64** · [Setup herunterladen](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/raw/refs/tags/v0.4.0/JARVIS-Setup-0.4.0.exe) · [Als ZIP laden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/archive/refs/tags/v0.4.0.zip)

## Installieren oder aktualisieren

1. Beende eine laufende Version über das JARVIS-Symbol neben der Windows-Uhr. Offene Timer enden dabei.
2. Starte **JARVIS-Setup-0.4.0.exe** mit deinem üblichen Windows-Konto. Das Setup funktioniert nach dem Herunterladen offline. Bei einem Update ist keine vorherige Deinstallation nötig.
3. Öffne JARVIS im Startmenü. **Strg+J** öffnet die Leiste. Drücke **F2** für die Zentrale. Mit `hilfe` siehst du die Befehle.

Eine alte, manuell entpackte Kopie bleibt an ihrem bisherigen Ort. Nach der Umstellung nur die neue Installation verwenden. Der Installer ist nicht digital signiert. Bei unklarer Herkunft bitte nicht starten.

## Eigene Daten

Für die lokalen Funktionen brauchst du weder Phoenix noch BetterDiscord. Die Online-Funktionen brauchen deine eigenen Anmeldungen und die jeweilige Freigabe. Die App schützt die Anmeldedateien beim ersten Start im Windows-Profil. Der Datenordner `%LOCALAPPDATA%\jarvis` bleibt bei Updates und beim Deinstallieren erhalten. Auf einem neuen Gerät ist eine neue Anmeldung nötig.

## Datei überprüfen

SHA-256 von `JARVIS-Setup-0.4.0.exe`

```text
0ee1cbaf35e028697e4e24105c2368e14d70c007d7fcc38df8d3ae1946a56d50
```

Für den Vergleich in PowerShell im Downloadordner `Get-FileHash .\JARVIS-Setup-0.4.0.exe` ausführen. Die Prüfsumme erkennt eine veränderte Datei beim Vergleich. Sie ersetzt keine Signatur.
