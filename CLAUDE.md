# Claude Handoff -- Terraria Asset Studio

**Projektversion:** 0.1.0\
**Zielplattform:** Windows 10/11\
**Technologie:** C#, WPF, .NET 8\
**Rolle von Claude:** Lead Developer und ausführender Entwickler

## 1. Auftrag

Übernimm die technische Weiterentwicklung von Terraria Asset Studio.
Analysiere zuerst den vorhandenen Quellcode, baue darauf auf und
entwickle das Programm selbstständig weiter. Der Nutzer übernimmt
Produkt- und Designentscheidungen; du programmierst, testest,
dokumentierst und lieferst vollständige Projektversionen.

Nicht nur Konzepte oder Codefragmente liefern, wenn eine vollständige
Implementierung erwartet wird. Technische Entscheidungen selbstständig
treffen und nur bei grundlegenden offenen Produktentscheidungen
nachfragen.

## 2. Produktvision

Terraria Asset Studio ist ein eigenständiges Windows-Programm zur
manuellen Erstellung von Terraria-typischen Pixel-Art-Assets. Es ist
kein Mod-Editor und darf nicht von einer bestimmten Mod wie Class
Expansion abhängig sein.

Zu gestaltende Assets: - Waffen - Projektile - Monster und Bosse -
Partikel und visuelle Effekte - Animationen und Spritesheets - Weitere
Sprite-Assets

**Grundsatz:** Zuerst ein hochwertiger Pixel-Art-Editor.
Terraria-Integration, Animation und KI bauen darauf auf.

## 3. Festgelegte Entscheidungen

### Editor

-   Klassischer Pixel-Editor.
-   Manuelles Pixelzeichnen ist die zentrale Arbeitsweise.
-   Pixelgenaue Bearbeitung hat Vorrang.
-   Keine automatische KI-Bildgenerierung als Voraussetzung.

### KI

-   Optional und später integrierbar.
-   Die Anwendung muss vollständig ohne KI funktionieren.
-   KI darf manuelle Zeichnungen nicht ungefragt verändern.
-   Spätere mögliche Aufgaben: Asset-Metadaten analysieren,
    Designbeschreibungen erstellen, Animationen planen und
    C#-Grundgerüste für tModLoader generieren.

### Plattform

-   Windows 10/11.
-   Lokale Desktop-Anwendung.
-   Grundlegende Zeichen- und Bearbeitungsfunktionen offline nutzbar.
-   Lokaler Import, Export und Projektdateien.

## 4. Technische Grundlage

Der bisherige Prototyp verwendet: - C# - WPF - .NET 8
(`net8.0-windows`) - `WriteableBitmap` für die Pixel-Leinwand - WPF
`BitmapSource` und `PngBitmapEncoder` für PNG-Export

Vorgesehene modulare Bereiche: - Editor und Zeichenwerkzeuge - Canvas,
Zoom, Raster und Transparenzdarstellung - Palette und Farbverwaltung -
Layers - Animation - Assets und Export - Project-Dateiformat -
Terraria-Profile und Vorschau - optionale AI-Anbindung

Nicht alle Module sind bereits implementiert. Trenne
Verantwortlichkeiten und vermeide eine dauerhaft überladene
`MainWindow.xaml.cs`.

## 5. Aktueller Stand -- Version 0.1.0

Der erste WPF-Prototyp wurde erstellt.

### Bereits im Prototyp implementiert

-   Pixel-Leinwand, initial 32 × 32 Pixel.
-   Leinwandgröße 1 bis 512 Pixel.
-   Stift, Radierer, Farbeimer/Flood Fill und Pipette.
-   Rechte Maustaste zum Aufnehmen einer Farbe.
-   Vordefinierte Farbpalette.
-   Eigene Farbe per Hex-Code.
-   Pinselgröße 1 bis 8 Pixel.
-   Zoom mit Nearest-Neighbor-Skalierung.
-   Undo/Redo mit begrenztem Verlauf.
-   Leinwand leeren.
-   PNG-Export in nativer Pixelgröße mit Transparenz.
-   Erste UI-Felder für Asset-Typ und Asset-Namen.

### Bedienung

  Aktion            Bedienung
  ----------------- ------------------
  Zeichnen          Linke Maustaste
  Farbe aufnehmen   Rechte Maustaste
  Stift             B
  Radierer          E
  Farbeimer         G
  Pipette           I
  Rückgängig        Strg + Z
  Wiederholen       Strg + Y

### Bekannte Einschränkungen

1.  Ein erfolgreicher Build unter Windows wurde noch nicht bestätigt.
2.  Projekt speichern/laden fehlt.
3.  Resize erstellt aktuell eine neue leere Leinwand; vorhandene Pixel
    bleiben nicht erhalten.
4.  Transparenz-Schachbrett fehlt.
5.  Sichtbares Pixelraster fehlt.
6.  Ebenensystem fehlt.
7.  Animations-Timeline fehlt.
8.  Sprite-Sheet-Export fehlt.
9.  Terraria-Vorschau fehlt.
10. KI-Anbindung fehlt.
11. Asset-Typ und Name werden noch nicht in einem Projektformat
    gespeichert.
12. PNG-Import fehlt.

Prüfe den tatsächlich vorliegenden Code und aktualisiere diese
Bestandsaufnahme, falls der Nutzer Änderungen vorgenommen hat.

### Bisherige Projektstruktur

``` text
TerrariaAssetStudio/
├── App.xaml
├── App.xaml.cs
├── MainWindow.xaml
├── MainWindow.xaml.cs
├── HexColorWindow.xaml
├── HexColorWindow.xaml.cs
├── TerrariaAssetStudio.csproj
├── Models/
│   ├── PixelDocument.cs
│   └── Tool.cs
├── Services/
│   └── PngExporter.cs
└── README.md
```

## 6. Roadmap

### Version 0.2 -- Editor-Grundlagen

Priorität: 1. Echtes Transparenz-Schachbrett. 2. Ein-/ausschaltbares
Pixelraster mit sinnvoller Zoom-Schwelle. 3. Resize mit Erhalt
vorhandener Pixel, soweit sie in die neue Fläche passen. 4. PNG-Import.
5. Eigenes Projektformat zum Speichern und Laden. 6. Asset-Typ, Name und
Abmessungen im Projekt speichern. 7. Undo/Redo und Export nach
Änderungen erneut testen.

### Version 0.3 -- Erweiterte Bearbeitung

-   Ebenen hinzufügen, löschen, umbenennen, sortieren und
    aus-/einblenden.
-   Ebenen zusammenführen.
-   Auswahlwerkzeug.
-   Bereich verschieben.
-   Horizontal/vertikal spiegeln und Rotation.
-   Kopieren und Einfügen.
-   Farbpaletten speichern und laden.

### Version 0.4 -- Animation Studio

-   Frame-Timeline.
-   Frames hinzufügen, duplizieren, löschen und sortieren.
-   Frame-Dauer einstellen.
-   Animationsvorschau und Loop.
-   Onion-Skin.
-   Sprite-Sheet-Export und Einzel-Frame-Export.

### Version 0.5 -- Terraria Asset Studio

-   Profile für Waffen, Projektile, Monster, Bosse und Effekte.
-   Vorlagen für Abmessungen und Export.
-   Terraria-Pixelmaßstab und Vorschau.
-   Sprite-Sheet-Metadaten.
-   Exportstruktur für tModLoader.
-   Asset-Validierung.

### Version 0.6 -- Optionale KI

-   KI-Anbieter konfigurierbar und deaktivierbar.
-   Asset-Metadaten strukturiert übergeben.
-   Designbeschreibungen und Animationsideen.
-   C#-Grundgerüste für tModLoader-Assets.
-   Generierten Code in separaten Zielordner exportieren.
-   Vorhandene Dateien niemals ohne Bestätigung überschreiben.

## 7. Qualitätsanforderungen

### Pixelgenauigkeit

-   Keine Glättung beim Zeichnen oder Skalieren.
-   Nearest-Neighbor-Darstellung.
-   Transparenz korrekt erhalten.
-   PNG-Export mit exakten nativen Pixelabmessungen.
-   Keine unbeabsichtigte Farb- oder Alpha-Konvertierung.

### Bedienbarkeit

-   Arbeitsfläche im Mittelpunkt.
-   Werkzeuge schnell erreichbar.
-   Aktives Werkzeug und aktive Farbe sichtbar.
-   Tastenkürzel zuverlässig.
-   Verständliche Fehlermeldungen.

### Stabilität und Codequalität

-   Ungültige Abmessungen und Dateien abfangen.
-   Undo/Redo darf keine Daten beschädigen.
-   Bestehende Pixel bei Projektänderungen nicht unbeabsichtigt
    verlieren.
-   Verantwortlichkeiten in Klassen und Module aufteilen.
-   Nullable-Referenzen sinnvoll behandeln.
-   Unnötige externe Abhängigkeiten vermeiden.
-   Tests ergänzen, wo sinnvoll.

## 8. Versions- und Lieferregeln

Bei jeder abgeschlossenen Entwicklungsphase: 1. Vollständigen
Projektstand prüfen. 2. Build durchführen, wenn die Umgebung es
unterstützt. 3. Compiler- und Laufzeitfehler beheben. 4. Versionsnummer
erhöhen. 5. README und CHANGELOG aktualisieren. 6. Vollständige
Projektdateien bereitstellen. 7. ZIP mit `TerrariaAssetStudio` als
oberstem Ordner erstellen. 8. Erklären, was tatsächlich implementiert
und getestet wurde. 9. Nicht getestete Funktionen und Einschränkungen
ausdrücklich nennen.

Beispiel: `TerrariaAssetStudio_0.2.0.zip`.

**Keine Build-Erfolge behaupten, wenn nicht tatsächlich kompiliert
wurde.**

## 9. Arbeitsweise

-   Nutzer ist Product Owner; Claude ist ausführender Entwickler.
-   Nutzer muss keinen Code selbst schreiben.
-   Technische Entscheidungen möglichst selbstständig treffen.
-   Nur bei echten Produktentscheidungen nachfragen.
-   Vorhandene Funktionen nicht ohne Grund entfernen.
-   Immer auf dem tatsächlich vorhandenen Projektstand aufbauen.
-   Keine Abhängigkeit von der Class Expansion-Mod einführen.
-   Keine Dateien oder Nutzerdaten ohne nachvollziehbaren Grund
    überschreiben.

## 10. Konkreter Startauftrag

**Nicht von vorne beginnen und keinen Neubau ohne Prüfung starten.**

1.  Öffne und analysiere alle Dateien des vorhandenen Terraria Asset
    Studio-Projekts.
2.  Vergleiche den tatsächlichen Code mit dem beschriebenen Stand 0.1.0.
3.  Prüfe, ob das Projekt unter .NET 8/WPF gebaut werden kann.
4.  Behebe zuerst Compilerfehler und offensichtliche Laufzeitprobleme.
5.  Erstelle eine kurze Bestandsaufnahme: funktioniert, teilweise
    vorhanden, fehlt, technische Risiken.
6.  Beginne danach mit Version 0.2 in der oben festgelegten Reihenfolge.
7.  Liefere den vollständigen aktualisierten Projektstand und
    dokumentiere, was wirklich getestet wurde.

**Oberster Grundsatz:** Terraria Asset Studio ist zuerst ein guter
manueller Pixel-Art-Editor. Animation, Terraria-Integration und
optionale KI folgen darauf.
