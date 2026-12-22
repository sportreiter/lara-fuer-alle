# Rezept: Gedächtnis mit Quellen

**Stand: im Alltag erprobt mit einer SQLite-Datenbank und rund 2.000 Einträgen (Dezember 2026).**

Ein Sprachmodell lernt aus euren Gesprächen nicht dauerhaft dazu. Ein Gedächtnis ist deshalb eine eigene, private Sammlung, in der es nachschlagen kann.

## Was in jeden Eintrag gehört

- **Aussage** in ein bis drei Sätzen
- **Art:** Fakt, Entscheidung, Ziel, Erfahrung, offene Frage oder Vermutung
- **Herkunft:** von dir bestätigt, von dir gesagt, vom System belegt oder nur gefolgert
- **Quelle und Datum**
- **Nachfolger:** Eine neue Aussage löst die alte ab. Gelöscht wird nichts, so bleibt der Weg nachvollziehbar.

## Drei Bausteine, die den Unterschied machen

1. **Überblick beim Gesprächsstart.** Der Assistent bekommt automatisch eine kurze Übersicht: Profil, Ziele, Neues der letzten Tage, offene Fragen. Nur Titel, Einzelheiten schlägt er nach.
2. **Nächtliche Pflege.** Ein geplanter Lauf liest die Gespräche des Tages, speichert Gesichertes und löst Überholtes ab. Er hat eine Obergrenze für Änderungen und schreibt einen Nachweis, was er getan hat.
3. **Nachfragen statt raten.** Passt etwas nicht zusammen, wird daraus eine offene Frage an dich.

## Was bei uns schiefging

- **Eine erfundene Figur.** Die KI nannte in einem Gespräch über einen Roman einen Namen, den es im Buch nicht gibt. Im Gedächtnis stand es richtig, sie hatte nur nicht nachgesehen. Geholfen hat, die Namensliste bei jedem Gesprächsstart mitzugeben, statt nur „bitte nachschlagen“ zu verlangen.
- **Dieselbe Person mehrfach.** Spitzname und voller Name wurden zu zwei Menschen. Heute gilt: ein Mensch, ein Eintrag, mit seinen Beziehungen.
- **Verlorene Zwischentöne.** Beim automatischen Übernehmen alter Daten ging ein wichtiges Wort verloren, und eine Aussage wurde falsch. Alte Bestände deshalb nie ungeprüft übernehmen.

## Brauche ich eine Vektordatenbank?

Für den Anfang nicht. Eine normale Textsuche (bei SQLite: FTS5) hat uns bisher gereicht. Eine Vektorsuche findet auch Ähnliches mit anderen Worten, prüft aber nicht, ob etwas stimmt oder noch gilt. Herkunft und Datum sind wichtiger.

## Menschen im Gedächtnis

Merke dir über andere nur, was ein guter Freund auch behalten würde. Gesundheit, Geld und Streitigkeiten anderer gehören nicht hinein.

## Kleiner Test mit erfundenen Daten

Speichere: „Projekt Blau liegt auf dem Laptop.“ Später: „Projekt Blau liegt jetzt auf dem Server.“ Frage in einem **neuen** Gespräch, wo das Projekt liegt. Erwartet: der Server, mit Datum der Änderung.

## Grenzen

Auch mit Gedächtnis kann eine KI Falsches behaupten. Frag bei Wichtigem nach der Quelle. Die Datenbank ist sehr persönlich: nur privat speichern, verschlüsselt sichern, nie in ein öffentliches Projekt legen.
