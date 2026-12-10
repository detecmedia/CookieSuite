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

## Kubernetes-Server: Speicherproblem

Auf dem Kubernetes-Server war die Root-Partition trotz einer 160-GB-Festplatte zu 76 % belegt:

```text
/dev/sda1  150G  110G  35G  76% /
```

Die Untersuchung mit `du` zeigte, dass `/srv` etwa 101 GB belegte. Ursache war:

```text
/srv/big-empty-file
```

Die Datei war 100 GB groß. Zur Prüfung wurden die ersten Bytes mit `hexdump` und anschließend die gesamte Datei mit `cmp` gegen `/dev/zero` verglichen. `cmp` meldete zwar Rückgabecode 1, aber nur wegen des Dateiende-Vergleichs mit der unendlichen Gerätedatei `/dev/zero`:

```text
EOF on /srv/big-empty-file after byte 107374182400
```

Bis zum Dateiende gab es keine Abweichung; die Datei bestand vollständig aus Nullbytes und enthielt keine Nutzdaten. Sie wurde daher nicht gelöscht, sondern auf 0 Bytes gekürzt:

```bash
sudo truncate -s 0 /srv/big-empty-file
```

Ergebnis:

```text
/dev/sda1  150G  9.1G  135G  7% /
```

## `faulty-app` auf Kubernetes

Die von der Entwicklung abgelegte Anwendung lag unter `/root/faulty-app`. Die Service-Definition war korrekt, in den übrigen Manifests wurden jedoch drei Fehler gefunden:

1. Die ConfigMap hieß `faulthy-configmap`, während das Deployment `faulty-configmap` referenzierte.
2. Das Container-Image war als `nginx:alpin` geschrieben; korrekt ist `nginx:alpine`.
3. Die Liveness-Probe prüfte `/o`; der Nginx-Standardpfad ist `/`.

Vorgesehene Korrekturen:

```bash
sudo sed -i 's/faulthy-configmap/faulty-configmap/g' /root/faulty-app/configmap.yaml
sudo sed -i 's/nginx:alpin/nginx:alpine/g' /root/faulty-app/deployment.yaml
sudo sed -i 's|path: /o|path: /|' /root/faulty-app/deployment.yaml
```

Anschließend werden ConfigMap, Deployment und Service erneut angewendet und der Rollout geprüft:

```bash
kubectl apply -f /root/faulty-app/configmap.yaml
kubectl apply -f /root/faulty-app/deployment.yaml
kubectl apply -f /root/faulty-app/service.yaml
kubectl rollout status deployment/faulty-app
```

Der Rollout wurde erfolgreich abgeschlossen. Der Pod läuft mit `1/1 Running`; der Service `faulty-service` ist als interner `ClusterIP`-Service auf Port 80 vorhanden.
