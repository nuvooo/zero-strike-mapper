# Arcfall Mapper für Zero Strike

[**Mapper 0.7.0 für Windows herunterladen**](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.7.0/Arcfall-Mapper-0.7.0-win64.zip) · [**Kupfermarkt herunterladen**](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.7.0/cm_kupfermarkt.zip)

[Alle Versionen und Prüfsummen](https://github.com/nuvooo/zero-strike-mapper/releases)

**Windows 10 oder 11 · 64 Bit · 149 MiB**

## Die erste eigene Karte

1. Entpacke das gesamte Mapper-ZIP in einen eigenen Ordner und starte `Arcfall Mapper.exe`. Der Kartencompiler ist enthalten.
2. Wähle **Neu → Eigene Karte** für einen eigenen Grundriss oder **Neu → Kupfermarkt** für ein Beispiel mit 342 bearbeitbaren Objekten.
3. Zeichne einen **Wandzug**, setze mit **Öffnung** Türen und Fenster ein oder baue unter **Architektur** aus acht anpassbaren Baugruppen. Über **Formen** kannst du eigene Konturen zeichnen.
4. Bearbeite einzelne Flächen mit dem **Pinsel**. **Serie** verteilt Kopien in Reihen und Kreisen. Mit **Licht** siehst du eine Vorschau der Beleuchtung.
5. Kontrolliere die Startpunkte im **Spielbarkeitscheck** und die Laufwege mit **Prüfen**. Für den Spieltest wählst du unter **Datei → Spiel verbinden** die `arcfall.exe` deiner Zero-Strike-Installation.
6. Mit **Licht backen** erstellst du ein ZIP zum Teilen. Andere können es über **Import** als eigenes Projekt öffnen.

## Kupfermarkt spielen oder umbauen

Das separate ZIP enthält die spielbare Karte mit Licht und Navigation sowie das bearbeitbare Projekt. Zum Spielen kopierst du `assets/maps/cm_kupfermarkt.amap` in den gleichnamigen Kartenordner deiner Spielinstallation und gibst in der Spielkonsole `host cm_kupfermarkt` ein. Zum Bearbeiten wählst du im Mapper unter **Import** direkt das ZIP aus.

## Kompatibilität

- Alle Vorlagen verwenden Materialien aus **Zero Strike 0.1.16**. Der Mapper kennzeichnet Materialien, die in dieser Spielversion fehlen, mit **Extra**. Das Spiel ist separat erhältlich.
- Zum Bearbeiten der Originalkarten brauchst du die zugehörigen `.map`-Quelldateien und Modelle im Quellprojekt. Sie sind im Download nicht enthalten. Bei Änderungen an Modellteilen musst du die Kollision separat anpassen.
