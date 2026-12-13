# Monsterwelle

Ein Monster-Sammel-Roguelike für einen Spieler. Es läuft komplett offline: Eine einzige HTML-Datei, kein Server und keine Installation nötig.

**Starten:** `index.html` per Doppelklick im Browser öffnen (Chrome, Edge oder Firefox).
Spielstand und Monsterdex werden lokal im Browser gespeichert (localStorage).

## Spielprinzip

- Vor jedem Lauf wählst du Startmonster im Wert von bis zu 10 Punkten.
- Jede Welle bringt einen Kampf:
  - Wilde Monster kannst du fangen.
  - Jede 5. Welle kämpfst du gegen einen Trainer.
  - Jede 10. Welle kämpfst du gegen einen Hüter. Danach wird dein Team vollständig geheilt.
- Alle 10 Wellen wechselt das Gebiet. Es gibt 10 Biome mit eigenen Typen.
- Nach jeder Welle wählst du 1 von 3 Belohnungen (neu würfeln kostet Taler), kaufst im Laden ein und verteilst Items.
- In Welle 50 wartet die Championesse. Danach geht es auf Wunsch im Endlosmodus weiter.
- Gefangene Arten schalten ihre Entwicklungsreihe dauerhaft als Startmonster frei.

## Regeln im Stil von Generation 1–3

- 17 Typen (ohne Fee) mit der klassischen Typentabelle.
- Physisch oder speziell hängt vom Typ der Attacke ab (Regel aus Gen 1–3).
- Schadens- und Fangformel nach Gen 3, Volltreffer ×2, gleicher Typ (STAB) ×1,5.
- DVs/IVs (0–31) und 25 Wesen mit +10 %/−10 %.
- Fähigkeiten, z. B. Einschüchtern, Schweben, Robust, Statik, Wetter-Fähigkeiten und Notfall-Boosts.
- Getragene Items, z. B. Lebensmoos, Heilbeere, Flinkklaue, Glücksei, Typ-Amulette.
- Statusprobleme: Verbrennung, Gift, schweres Gift, Paralyse, Schlaf, Gefroren, dazu Verwirrung und Zurückschrecken.
- Wetter: Regen, Sonne, Sandsturm, Hagel.
- Statuswerte −6 bis +6, AP (Attackenpunkte), Entwicklung nach Level, neue Attacken beim Level-Up, Technik-Disks.

## Inhalt

- 86 eigene Kreaturen in 41 Entwicklungsreihen, darunter 4 legendäre Monster.
- Über 110 Attacken.
- Alle Grafiken werden im Spiel prozedural als Pixel-Art erzeugt. Es gibt keine fremden Bilddateien.

Die Kreaturen, Namen und Grafiken sind eigene Entwürfe. Es werden keine Pokémon-Figuren, -Namen oder -Grafiken verwendet.

## Bedienung

| Aktion | Eingabe |
| --- | --- |
| Menüpunkt wählen | Klick oder Taste 1–9 |
| Text überspringen | Klick auf das Textfeld, Leertaste oder Enter |
| Zurück | Esc |
| Spieltempo und Ton | Schalter oben rechts |
