# Rezept: Vollständiges Backup mit täglicher Probe-Wiederherstellung

**Status: auf einer realen Installation geprüft (VPS mit Debian 13, Restic, NAS per SFTP über WireGuard). Architektur und Beispiele, keine fertige Installation.**

## Idee

Ein Backup ist erst etwas wert, wenn man es **zurückholen** kann. Deshalb: verschlüsselt sichern, danach automatisch eine Stichprobe wiederherstellen und mit dem Original vergleichen. Schlägt etwas fehl, kommt eine Benachrichtigung.

## Bausteine

- **Restic**: verschlüsselt, dedupliziert, kann SFTP. Das Passwort liegt in einer Datei mit Rechten `0600`, nie im Skript.
- **Ziel**: ein NAS oder anderer Speicher, erreichbar nur über ein VPN (z. B. WireGuard), mit einem eigenen SSH-Schlüssel, der nur für das Backup dient.
- **systemd-Timer** statt Cron: Logs im Journal, saubere Abhängigkeiten, Fehler-Hook möglich.
- **Datenbanken** (SQLite) nicht im laufenden Zustand kopieren, sondern vorher konsistent sichern (`sqlite3 db ".backup ziel"` oder die Python-Methode `Connection.backup`).

## Die häufigste Lücke: „Was ist eigentlich alles drin?“

Bei uns war das Datenbackup vollständig, aber die **später hinzugefügten Automatisierungen** des Assistenten (Skripte, Timer, Prompts, Notizen) fehlten. Bei einem Totalausfall wären keine Daten verloren gegangen, aber die Automatik hätte neu gebaut werden müssen.

**Regel:** Nach jeder neuen Automatisierung prüfen, ob ihr Ordner im Backup ist. Typische Kandidaten:

- eigene Skripte (`/opt/<projekt>`, `~/bin`)
- systemd-Units und Drop-ins (`/etc/systemd/system`)
- Webserver-Konfiguration
- Konfigurations- und Zugangsdateien (im Restic-Repo verschlüsselt – trotzdem nie in Git)
- Notizen/Gedächtnis des Assistenten

Weglassen kann man, was sich automatisch neu installieren lässt (z. B. Python-venvs, Caches).

## Beispiel-Skizze

```sh
#!/bin/sh
set -eu
umask 077
export RESTIC_PASSWORD_FILE=/etc/<backup>/restic-password
R="restic -o sftp.command=/etc/<backup>/nas-sftp -r sftp:<user>@<nas>:/<pfad>/restic"

$R backup /opt/<projekt> /etc/systemd/system /etc/caddy --tag automation \
  --exclude '**/venv*' --exclude '**/__pycache__'

# Probe-Wiederherstellung
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT
$R restore latest --tag automation --target "$T" --include /opt/<projekt>/wichtig.conf
cmp /opt/<projekt>/wichtig.conf "$T/opt/<projekt>/wichtig.conf"

$R forget --tag automation --keep-daily 14 --keep-weekly 8 --keep-monthly 12
echo BACKUP_AND_RESTORE_OK
```

`nas-sftp` ist ein kleines Wrapper-Skript für `ssh -s <user>@<nas> sftp` mit festem Schlüssel und `StrictHostKeyChecking=yes`.

Anbinden lässt es sich zum Beispiel als `ExecStartPost=` in einem Drop-in des bestehenden Backup-Dienstes – so läuft es direkt danach, und ein Fehler löst dieselbe Benachrichtigung aus.

## Zusätzlich regelmäßig

- `restic check` (prüft die Integrität des Repositorys)
- Gelegentlich eine **vollständige** Wiederherstellung in ein leeres Verzeichnis testen
- Das Restic-Passwort an einem zweiten sicheren Ort aufbewahren – ohne Passwort ist das Backup wertlos

## Grenzen

- Ein Backup auf ein NAS im selben Haushalt schützt nicht vor Feuer oder Einbruch; für Wichtiges eine zweite Kopie außer Haus erwägen.
- `forget` ohne `prune` gibt keinen Speicher frei; `prune` braucht eine exklusive Sperre und sollte nicht parallel zu anderen Läufen gestartet werden.
