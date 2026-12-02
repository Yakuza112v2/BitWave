# BitWave

<img src="bitwave/ui/icon512.png" alt="BitWave-Logo" width="160">

BitWave ist eine Windows-App zum Offline-Speichern von Musik aus deinem eigenen TIDAL-Konto. Betreuung: [Yakuza112v2](https://github.com/Yakuza112v2).

## Funktionen

- **Download-Verlauf:** Über „VERLAUF“ unten in der Warteschlange erreichst du die ab dieser Version gespeicherten Downloads. Alben und Playlists zeigen aufklappbar ihre Titel und Speicherzeitpunkte. Suche nach Namen, Künstlern und Titeln, filtere den Inhaltstyp oder sortiere nach dem Alter. „Verlauf leeren“ entfernt ausschließlich die Verlaufsliste.
- **Logo-Equalizer:** Unter „Einstellungen → Darstellung“ stehen Wasserwellen, Punktbalken, laufende Punkte und „Deaktiviert“ zur Auswahl. Die Animation folgt dem Audio der Hörprobe. Hier lässt sich auch der Tab „Mein TIDAL“ ausblenden.
- **Dateinamen:** Optional verwendet BitWave nur den ersten Titelkünstler. Die Einstellung für den Hauptkünstler des Albumordners verändert nicht mehr den Künstler im Dateinamen. Vorhandene Dateien behalten ihre Namen und werden weiterhin erkannt.
- **Diagnose:** Berichte können CPU, GPU, RAM und Bildschirm enthalten. „Hardwareinformationen ausblenden“ unter „Einstellungen → Diagnose“ lässt diese Angaben weg. Die ausführliche Diagnose protokolliert zusätzlich CPU-Auslastung sowie langsame und geschätzt ausgelassene Frames.

- TIDAL nach Künstlern, Alben und Titeln durchsuchen; Suchergebnisse nach verfügbarer Audioqualität sortieren und auf Hi-Res filtern.
- Playlists und Favoriten aus „Mein TIDAL“ abrufen und herunterladen. Titel lassen sich direkt aus den TIDAL-Favoriten entfernen.
- Vorhandene Musik im Musik- und Download-Ordner erkennen und doppelte Downloads vermeiden.
- Neu hinzugefügte Playlist-Titel erkennen sowie Downloads und Wiedergabe in der App steuern.
- Namensgleiche Künstler anhand der eigenen Mediathek zuordnen: eindeutige Wechsel rückgängig machen oder unsichere Vorschläge bestätigen. TIDAL-Favoriten bleiben dabei unverändert.
- Auf gemeinsam genutzten Künstlerprofilen erkannte fremde Veröffentlichungen getrennt anzeigen und von Benachrichtigungen und automatischen Downloads ausschließen.

Fehlende Künstlerbiografien lassen sich unter „Einstellungen → Darstellung“ optional mit Texten von Wikipedia oder Discogs und verlinkter Quellenangabe ergänzen. Die Funktion ist standardmäßig ausgeschaltet.

## Downloads

BitWave wird ausschließlich für **Windows** veröffentlicht.

| Windows-System | Download |
| --- | --- |
| Intel/AMD, 64 Bit | `bitwave_windows-x64.zip` |

Die offiziellen Downloads findest du unter [Releases](https://github.com/Yakuza112v2/BitWave/releases). Entpacke das gesamte ZIP-Archiv und starte `BitWave.exe` im enthaltenen Ordner. Für die Anmeldung und Musikwiedergabe benötigst du ein kostenpflichtiges TIDAL-Konto. Speichere nur Inhalte, zu deren Nutzung du berechtigt bist.

## Einstellungen

Deine Einstellungen und Anmeldedaten liegen im Datenordner `%APPDATA%\BitWave`.

## Updates

Die optionale Update-Prüfung verwendet ausschließlich **Yakuza112v2/BitWave**. Vor der Installation prüft die App eine mit dem eigenen BitWave-Schlüssel signierte Prüfsummenliste. Nicht signierte, manipulierte oder ältere Updates werden abgelehnt.

**0.2.10 ist eine reguläre Version** und wird sowohl von 0.2.3 als auch von 0.2.3-Beta über die Update-Prüfung erkannt. Deine Einstellungen bleiben im oben genannten Datenordner erhalten.

[0.2.10 für Windows herunterladen](https://github.com/Yakuza112v2/BitWave/releases/download/v0.2.10/bitwave_windows-x64.zip)

## Download prüfen

Lade zusammen mit dem ZIP-Archiv die Dateien `SHA256SUMS` und `SHA256SUMS.sig` herunter. Vergleiche unter PowerShell die Prüfsumme deines Downloads mit der entsprechenden Zeile in der Liste:

```powershell
(Get-FileHash .\bitwave_windows-x64.zip -Algorithm SHA256).Hash.ToLower()
Select-String -Path SHA256SUMS -Pattern bitwave_windows-x64.zip
```

Die beiden Prüfsummen müssen identisch sein. Die Signatur lässt sich zusätzlich mit Git Bash und OpenSSL 3 überprüfen. Dieser öffentliche Schlüssel ist auch fest in der App hinterlegt:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAjQFMgwjIhp1dbcCAy31oUy4jX3E80+28Fb+MpQ+nZJA=
-----END PUBLIC KEY-----
```

```bash
printf '%s\n' '-----BEGIN PUBLIC KEY-----' 'MCowBQYDK2VwAyEAjQFMgwjIhp1dbcCAy31oUy4jX3E80+28Fb+MpQ+nZJA=' '-----END PUBLIC KEY-----' > bitwave-release.pem
base64 --decode < SHA256SUMS.sig > SHA256SUMS.sig.bin
openssl pkeyutl -verify -pubin -inkey bitwave-release.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig.bin
grep -v '^#' SHA256SUMS | tr -d '\r' | shasum -a 256 --ignore-missing -c -
```

Die Signaturprüfung muss `Signature Verified Successfully` ausgeben. Die Prüfsummenprüfung muss für das heruntergeladene Archiv `OK` melden. Bei einer Abweichung darf die Datei nicht verwendet werden.

## Aus dem Quellcode starten

Benötigt werden Windows und Python 3.12 oder 3.13.

```powershell
poetry install --all-extras --with dev
poetry run python -m bitwave.bitwave_ui
```

## Windows-Paket erstellen

```bash
poetry run make build-windows
```

Die automatischen Windows-Builds laufen über GitHub Actions. Die benötigten Bau- und Veröffentlichungshelfer liegen unter `.github/build`. Der Workflow „Windows-Release“ erstellt und prüft die Pakete und signiert die Prüfsummen mit dem Repository-Geheimnis `BITWAVE_SIGNING_KEY`.
