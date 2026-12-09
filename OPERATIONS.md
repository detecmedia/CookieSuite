# CookieSuite – Betriebsdokumentation

## Architektur

- Laravel läuft als Docker-Container aus `ghcr.io/detecmedia/cookiesuite`.
- PostgreSQL 13 läuft in einem separaten Container mit persistentem Docker-Volume.
- Nginx läuft nativ auf dem Produktivserver und stellt HTTPS bereit.
- Die Anwendung ist nur lokal auf `127.0.0.1:8000` veröffentlicht; extern sind nur SSH, HTTP und HTTPS freigegeben.
- Die Produktionskonfiguration liegt ausschließlich auf dem Server in `/opt/cookiesuite/.env`.

## Erstinstallation bzw. Serverstruktur

```text
/opt/cookiesuite/
├── compose.yml
├── .env
├── backup.sh
└── backups/
```

Die Datei `.env` und private SSH-Schlüssel dürfen niemals committed oder in ein Docker-Image kopiert werden.

## Aktualisierung

GitHub Actions testet Pushes und Pull Requests. Pushes auf `main` bauen das Image, veröffentlichen es in GHCR und deployen anschließend automatisch über den eingeschränkten Server-Befehl:

```bash
sudo /usr/local/sbin/cookiesuite-deploy
```

Manuelles Update:

```bash
cd /opt/cookiesuite
sudo docker compose -f compose.yml pull app
sudo docker compose -f compose.yml up -d app
sudo docker compose -f compose.yml ps
curl -I http://127.0.0.1:8000
```

PostgreSQL wird beim App-Update nicht neu erstellt. Das Datenvolume bleibt erhalten.

## Betrieb und Diagnose

```bash
sudo docker compose -f /opt/cookiesuite/compose.yml ps
sudo docker compose -f /opt/cookiesuite/compose.yml logs --tail=100 app
sudo docker compose -f /opt/cookiesuite/compose.yml logs --tail=100 postgres
sudo nginx -t
sudo systemctl status nginx
sudo systemctl status postfix
```

## Backups

Der Root-Cronjob startet `/opt/cookiesuite/backup.sh` stündlich. Das Skript:

1. erstellt einen komprimierten PostgreSQL-Dump,
2. prüft ihn mit `gzip -t`,
3. schützt die lokale Datei mit `chmod 600`,
4. kopiert sie nach `/opt/cookiesuite-backups/` auf den Kubernetes-Server,
5. löscht lokale Backups nach 14 Tagen.

Lokale Prüfung:

```bash
sudo ls -lh /opt/cookiesuite/backups
sudo gzip -t /opt/cookiesuite/backups/*.sql.gz
```

Wiederherstellung eines Backups nach vorheriger Prüfung des Ziels:

```bash
gunzip -c /opt/cookiesuite/backups/cookiesuite_YYYY-MM-DD_HH-MM-SS.sql.gz \
  | sudo docker compose -f /opt/cookiesuite/compose.yml exec -T postgres \
      sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

## Sicherheit

- SSH: nur Public-Key-Anmeldung für `markus`; Root- und Passwort-Login sind deaktiviert.
- UFW erlaubt extern nur TCP 22, 80 und 443.
- Port 25 ist extern geschlossen; der Docker-Netzbereich darf intern zum lokalen Postfix verbinden.
- Der Deploy-Key für GitHub Actions ist getrennt vom persönlichen SSH-Key.
- Der Deploy-Befehl ist über eine eingeschränkte `sudoers`-Regel freigegeben.
- Backups enthalten möglicherweise personenbezogene Daten und sind nur für Root lesbar.

## Bekannte Einschränkung

Der SMTP-Versand funktioniert technisch. SPF, DKIM, DMARC und Reverse-DNS konnten ohne DNS-Zugriff nicht eingerichtet werden; deshalb können Nachrichten beim Empfänger im Spam landen.
