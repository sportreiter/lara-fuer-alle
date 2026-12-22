# Rezept: Nach einem VPS-Upgrade prüfen, ob alles ankommt

**Status: auf einer realen Installation geprüft (KVM-VPS, Debian 13, ext4, GPT). Befehle mit Bedacht ausführen – Schritt 3 ändert die Partitionstabelle.**

## Das Problem

Viele Hoster vergrößern beim Upgrade die **virtuelle** Festplatte, aber nicht die Partition darin. Das Panel zeigt dann z. B. 256 GB, das System nutzt weiter 128 GB. Bei uns blieb das monatelang unbemerkt.

## 1. Prüfen (nur lesend)

```sh
nproc                 # Anzahl Kerne
free -h               # Arbeitsspeicher
lsblk                 # Größe der Platte vs. Partitionen
df -h /               # tatsächlich nutzbarer Platz
```

Hinweis auf das Problem: `lsblk` zeigt die Platte deutlich größer als die Summe der Partitionen. `sfdisk -l` meldet dann oft „The backup GPT table is not on the end of the device“.

Übrigens: „Startlaufwerk: HDD“ in manchen Hoster-Panels bedeutet nur „startet von der Festplatte statt von einer ISO“, nicht, dass es eine langsame Festplatte ist.

## 2. Vorher sichern

- Daten-Backup aktuell? (siehe [Backup-Rezept](backup-mit-restore-test.md))
- Optional einen Snapshot im Hoster-Panel anlegen.
- Partitionstabelle sichern:

```sh
sudo sfdisk -d /dev/vda > vda.sfdisk.dump
sudo sgdisk --backup=vda.gpt.bin /dev/vda
```

## 3. Vergrößern (im laufenden Betrieb)

Nur möglich, wenn die Systempartition die **letzte** auf der Platte ist (häufig der Fall).

```sh
sudo growpart --dry-run /dev/vda 4   # zeigt die Änderung; Start und UUID müssen gleich bleiben
sudo growpart /dev/vda 4
sudo resize2fs /dev/vda4             # ext4; bei XFS: xfs_growfs /
```

`growpart` liegt im Paket `cloud-guest-utils`; falls es meldet, `sfdisk` oder `sgdisk` fehle, liegen diese oft nur in `/usr/sbin` – dann `PATH=$PATH:/usr/sbin` setzen.

## 4. Nachprüfen

```sh
lsblk; df -h /
sudo sgdisk -v /dev/vda      # Erwartung: "No problems found"
systemctl --failed
```

`/etc/fstab` verweist meist auf die Dateisystem-UUID; die ändert sich beim Vergrößern nicht.

## Grenzen

- LVM oder verschlüsselte Partitionen (LUKS) brauchen zusätzliche Schritte (`pvresize`, `lvextend`, `cryptsetup resize`).
- Verkleinern ist deutlich riskanter und nicht Teil dieses Rezepts.
