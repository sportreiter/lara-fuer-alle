# Rezept: Merken, wenn die Automatik ausfällt

**Stand: im Alltag erprobt mit systemd-Timern auf Debian 13 (Dezember 2026).**

Nächtliche Läufe sind bequem, bis einer still aufhört. Das Tückische daran: Du siehst keinen Fehler, sondern nur nichts.

## Was uns fast passiert wäre

Die Anmeldung unserer KI läuft regelmäßig ab. Die Warnung stand tagelang in einer Protokolldatei, die niemand las, und der Statusbericht meldete „keine Probleme“. Schlimmer: Auch die Fehler-Mails verschickt bei uns die KI. Wäre die Anmeldung abgelaufen, wären alle Läufe ausgefallen **und** die Meldung darüber auch.

**Merksatz:** Der Alarm darf nicht an dem hängen, was er überwacht.

## Fünf Prüfungen, die sich lohnen

1. **Datum der letzten echten Daten** statt „Dienst läuft“. Ein Lauf kann erfolgreich enden und trotzdem nichts Neues bringen.
2. **Ablaufdaten:** Anmeldungen, Zertifikate, Schlüssel und Domains. Warnung mindestens zehn Tage vorher.
3. **Fehlgeschlagene Dienste:** `systemctl --failed`
4. **Backup:** Datum und Ergebnis der letzten [Probe-Wiederherstellung](backup-mit-restore-test.md)
5. **Freier Speicher**

Diese Liste läuft jeden Morgen und steht als Erstes im Briefing, aber nur, wenn etwas auffällt.

## Ein zweiter, dummer Weg

Trag Ablaufdaten zusätzlich in deinen normalen Kalender ein. Der erinnert dich auch dann, wenn Server und KI schweigen.

## Fehler melden mit systemd

```ini
# /etc/systemd/system/mein-dienst.service.d/melden.conf
[Unit]
OnFailure=melden@%n.service
```

`melden@.service` ist ein kleiner eigener Dienst, der eine Nachricht verschickt. Am besten mit einem einfachen Mailprogramm und ohne KI. Begrenze ihn, zum Beispiel auf eine Nachricht je Dienst in sechs Stunden, sonst liest du sie bald nicht mehr.

## Kleiner Test

Lege einen Testdienst an, der absichtlich scheitert (`ExecStart=/bin/false`). Kommt die Nachricht an? Danach den Testdienst wieder entfernen.

## Grenzen

`OnFailure` greift nur, wenn ein Dienst startet und scheitert. Fällt der ganze Server aus, meldet sich niemand. Dafür brauchst du eine Prüfung von außen oder die Gewohnheit: kein Briefing am Morgen heißt nachsehen.
