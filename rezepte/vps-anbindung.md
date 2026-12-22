# Rezept: KI-Assistent sicher mit dem eigenen Server verbinden

**Stand: im Alltag erprobt mit Claude Code auf einem kleinen Debian-Server (Dezember 2026). Mit anderen Assistenten nicht getestet.**

## Zwei Wege

**A: Der Assistent arbeitet auf dem Server.** Ein Programm wie Claude Code läuft direkt dort. Du bedienst es per App, Browser oder Terminal. Das ist schnell eingerichtet und kann sehr viel, darf dann aber auch viel.

**B: Der Server bietet einzelne Werkzeuge an.** Der Assistent sieht nur, was du ihm gibst, zum Beispiel „Gedächtnis durchsuchen“. Dafür gibt es den offenen Standard MCP (Model Context Protocol). Das ist mehr Arbeit, aber enger begrenzt.

Wir nutzen beides: A zum Bauen und Pflegen, B für Gedächtnis und Fachmodule.

## So sind wir vorgegangen

1. **Zugang absichern:** Anmeldung nur mit Schlüssel, Firewall mit „alles zu außer dem Nötigen“. Siehe [quantensicher absichern](quantensicher.md).
2. **Backup zuerst:** Bevor die KI etwas ändern darf, muss die [Rückholung geklappt haben](backup-mit-restore-test.md).
3. **Mit Lesen anfangen:** Das erste Werkzeug zeigt nur den Zustand des Servers.
4. **Eigene Benutzer:** Jeder Dienst läuft mit einem eigenen Konto und darf nur in seine Ordner schreiben. Unter Linux hilft systemd mit `ProtectSystem=strict` und `ReadWritePaths=`.
5. **Zugangsdaten auslagern:** Sie liegen in Dateien, die nur der Dienst lesen darf, nie im Chat oder im Code.
6. **Freigaben festlegen:** Veröffentlichen, bezahlen, löschen und Mails an andere nur nach einem Ja.

## Was bei uns schiefging

- **Skripte blind gestartet.** Ein Skript hat statt der Hilfe sofort Daten geschrieben. Seitdem gilt: erst lesen, was ein Skript tut, dann starten.
- **Zwei Assistenten am selben Server.** Es war unklar, wer was geändert hatte. Heute schreibt nur einer.
- **„Alles aktuell“ ohne Nachweis.** Eine Meldung stimmte nicht, die Daten waren Tage alt. Heute nennt der Statusbericht je Bereich das Datum der letzten echten Daten.

## Kleiner Test

Lass deinen Assistenten freien Speicher, letzte Sicherung und fehlgeschlagene Dienste nennen. Prüfe eine der drei Angaben selbst. Erst wenn sie stimmt, kommt das nächste Werkzeug.

## Grenzen

Weg A gibt dem Assistenten viel Macht. Nimm dafür keinen Rechner, auf dem Unersetzliches ohne Backup liegt. Anmeldungen laufen ab, manche nach wenigen Wochen: siehe [Automatik überwachen](automatik-ueberwachen.md).
