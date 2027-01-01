# Arcfall Mapper für Zero Strike

[**Mapper 0.8.0 für Windows herunterladen**](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.8.0/Arcfall-Mapper-0.8.0-win64.zip) · [**Handbuch herunterladen**](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.8.0/Handbuch.html) · [**Bogenhof herunterladen**](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.8.0/cm_bogenhof.zip)

**Windows 10 oder 11 · 64 Bit · 157 MiB**

[Alle Versionen und Prüfsummen](https://github.com/nuvooo/zero-strike-mapper/releases) · [Weitere Beispielkarte Kupfermarkt](https://github.com/nuvooo/zero-strike-mapper/releases/download/v0.7.0/cm_kupfermarkt.zip)

## Neu in Version 0.8.0

- **Handbuch im Editor** – Drücke **F1** für die durchsuchbare Anleitung mit Bildern und Beispielen. Sie zeigt unter anderem, wie du Wände einziehst, Öffnungen schneidest und die Seite einer Brücke schließt. Die Datei `Handbuch.html` funktioniert auch offline im Browser.
- **Karten per MCP erstellen** – Der mitgelieferte lokale Server bietet 13 Werkzeuge. Ein verbundener KI-Assistent kann Karten anlegen, Baugruppen platzieren, Wände und Durchgänge bauen, die Navigation prüfen und das fertige ZIP exportieren. Die Windows-Ausgabe enthält die benötigte Node.js-Laufzeit.
- **Bogenhof** – Eine 5-gegen-5-Karte mit zwei Zielen, Arkaden und Marktständen. Das Beispiel zeigt, wie aus 14 Bauschritten ein spielbares und weiter bearbeitbares Projekt entsteht.

## Die erste eigene Karte

1. Entpacke das gesamte Mapper-ZIP in einen eigenen Ordner und starte `Arcfall Mapper.exe`. Der Kartencompiler ist enthalten.
2. Wähle **Neu → Eigene Karte** für einen eigenen Grundriss oder **Neu → Kupfermarkt** für ein Beispiel mit 342 bearbeitbaren Objekten.
3. Zeichne einen **Wandzug**, setze mit **Öffnung** Türen und Fenster ein oder baue unter **Architektur** aus acht anpassbaren Baugruppen. Über **Formen** kannst du eigene Konturen zeichnen.
4. Bearbeite einzelne Flächen mit dem **Pinsel**. **Serie** verteilt Kopien in Reihen und Kreisen. Mit **Licht** siehst du eine Vorschau der Beleuchtung.
5. Kontrolliere die Startpunkte im **Spielbarkeitscheck** und die Laufwege mit **Prüfen**. Für den Spieltest wählst du unter **Datei → Spiel verbinden** die `arcfall.exe` deiner Zero-Strike-Installation.
6. Mit **Licht backen** erstellst du ein ZIP zum Teilen. Andere können es über **Import** als eigenes Projekt öffnen.

## MCP einrichten

1. Wähle im Mapper **Hilfe → MCP-Konfiguration kopieren …** und dann **Codex (TOML)** oder **JSON**.
2. Füge den Eintrag in die Einstellungen deines MCP-Clients ein und verbinde ihn neu. Der Client startet den Server über stdio. **MCP** unten rechts im Editor öffnet die ausführliche Anleitung.
3. Probiere diesen Auftrag aus.

> Erstelle mit arcfall-mapper eine neue Altstadtkarte für zwei Teams mit je fünf Spielern. Baue einen Marktplatz, eine Mittelwand mit Tor und zwei Seitenwege. Prüfe Startpunkte und Ziele, zeige die Navigation und exportiere die Karte mit Beleuchtung.

Speichere Handarbeit vor dem Wechsel mit **Strg+S**. Öffne anschließend das Projekt in der Projektliste oder klicke auf **Neu laden**. Der MCP-Client erhält Zugriff auf die gespeicherten Projekte im konfigurierten Ordner.

## Bogenhof spielen oder umbauen

- **Bearbeiten** – Wähle im Mapper **Import** und öffne `cm_bogenhof.zip` direkt.
- **Spielen** – Kopiere `assets/maps/cm_bogenhof.amap` aus dem Karten-ZIP nach `assets/maps` deiner Spielinstallation. Öffne die Spielkonsole und gib `host cm_bogenhof` ein.
- **Nachbauen** – Die Datei `Beispiel.json` neben der Mapper-EXE enthält die Argumente für das MCP-Werkzeug `create_project`. Teil 2 des Handbuchs erklärt den Ablauf.

## Kompatibilität

- Alle Vorlagen verwenden Materialien aus **Zero Strike 0.1.16**. Der Mapper kennzeichnet Materialien, die in dieser Spielversion fehlen, mit **Extra**. Das Spiel ist separat erhältlich.
- Zum Bearbeiten der Originalkarten brauchst du die zugehörigen `.map`-Quelldateien und Modelle im Quellprojekt. Sie sind im Download nicht enthalten. Bei Änderungen an Modellteilen musst du die Kollision separat anpassen.
