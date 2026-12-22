# Rezept: VPS quantensicher absichern (Post-Quanten-Kryptografie)

**Status: auf einer realen Installation geprüft (Debian 13, OpenSSH 10, OpenSSL 3.5, Caddy 2.11, WireGuard). Keine Ein-Klick-Anleitung – Befehle vor dem Ausführen verstehen und an die eigene Umgebung anpassen.**

## Warum?

Behörden wie NSA und BSI empfehlen, jetzt mit der Umstellung auf Post-Quanten-Kryptografie (PQC) zu beginnen. Die Gefahr heißt *„heute mitschneiden, später entschlüsseln“*: Wer verschlüsselten Verkehr heute speichert, könnte ihn mit einem künftigen Quantencomputer knacken. Betroffen ist vor allem der **Schlüsselaustausch**. Signaturen (z. B. Zertifikate) zählen nur im Moment der Verbindung und sind weniger dringend.

Gute Nachricht: Aktuelle Software bringt die neuen Verfahren oft schon mit. Häufig muss man nur **prüfen**, nicht umbauen.

## 1. SSH

OpenSSH ab Version 10 bevorzugt standardmäßig das Hybridverfahren `mlkem768x25519-sha256` (klassisch + ML-KEM).

Prüfen (lesend):

```sh
ssh -V
sudo sshd -T | grep -E '^(kexalgorithms|passwordauthentication)'
```

Erwartung: `mlkem768x25519-sha256` steht vorn in `kexalgorithms`, und `passwordauthentication no` – Anmeldung nur mit Schlüssel. Auch der **Client** (Laptop, Tablet-App) muss das Verfahren beherrschen, sonst wird ein älteres ausgehandelt.

## 2. WireGuard (z. B. VPN zum NAS)

WireGuard nutzt Curve25519, das ist nicht quantensicher. WireGuard sieht dafür einen zusätzlichen **Pre-Shared Key (PSK)** pro Gegenstelle vor, der eine symmetrische Schutzschicht ergänzt.

Prüfen:

```sh
sudo wg show <interface> | grep -i preshared
```

Erwartung: `preshared key: (hidden)`. Fehlt er: mit `wg genpsk` erzeugen, auf **beiden** Seiten als `PresharedKey` eintragen und auf einem sicheren Weg übertragen (nicht per Chat oder E-Mail). Vorher die alte Konfiguration sichern; während der Umstellung kann die Verbindung kurz abreißen.

## 3. Website / TLS

OpenSSL ab 3.5 und aktuelle Webserver (z. B. Caddy) bieten `X25519MLKEM768` für TLS 1.3 meist schon von selbst an.

Prüfen (von einem Rechner mit OpenSSL ≥ 3.5):

```sh
echo | openssl s_client -connect example.org:443 -servername example.org 2>&1 | grep 'Negotiated TLS1.3 group'
for p in tls1 tls1_1; do echo | openssl s_client -connect example.org:443 -$p 2>&1 | grep -q 'Cipher is' && echo "$p offen" || echo "$p abgelehnt"; done
```

Erwartung: `X25519MLKEM768`, TLS 1.0/1.1 abgelehnt.

### HSTS ergänzen

HSTS sagt Browsern: „Diese Seite nur noch verschlüsselt öffnen.“ Das ist nicht quantenspezifisch, aber gute Praxis. Beispiel für Caddy:

```
example.org {
	header Strict-Transport-Security "max-age=31536000"
	...
}
```

Vorgehen: Konfiguration sichern → ändern → `caddy validate --config /etc/caddy/Caddyfile` → `systemctl reload caddy` → mit `curl -sI https://example.org | grep -i strict` prüfen.

**Vorsicht:** `includeSubDomains` und `preload` erst setzen, wenn **alle** Subdomains dauerhaft HTTPS können – das lässt sich nur schwer zurücknehmen.

## 4. Firewall

Kurz kontrollieren, dass nur Nötiges offen ist:

```sh
sudo ss -tulnp | grep -vE '127\.0\.0\.1|\[::1\]'
```

Eine leere Firewall beim Hoster ist in Ordnung, wenn auf dem Server selbst eine Firewall mit „alles sperren außer …“ läuft (z. B. UFW).

## Was man (noch) nicht selbst lösen kann

- **Zertifikats-Signaturen** (z. B. ECDSA P-256 von Let's Encrypt) sind noch klassisch – das stellen die Zertifizierungsstellen um.
- **Online-Banking**: Die Verschlüsselung liegt bei Bank und Browser; Geräte aktuell halten genügt.
- Die größere Alltagsgefahr bleibt **Phishing** – etwa Mails, die mit der „Quanten-Umstellung“ zur Kontobestätigung drängen.

## Rückweg

Jede Änderung (SSH, WireGuard, Webserver) vorher sichern; bei SSH eine zweite Sitzung offen halten, bis die neue Einstellung getestet ist.
