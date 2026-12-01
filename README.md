# InvoiceOps AI

Grundgerüst für eine Anwendung zur Rechnungsverarbeitung mit Python und FastAPI.
Rechnungsverarbeitung, KI-Anbindung, Datenbank und Benutzeroberfläche sind noch nicht implementiert.

## Struktur

```text
backend/
  config.py       # Einstellungen aus Umgebungsvariablen und .env
  main.py         # FastAPI-App mit Healthcheck
  Dockerfile
frontend/         # Vorbereitet für die Benutzeroberfläche
.env.example      # Konfigurationsvorlage für GitHub
docker-compose.yml
requirements.txt
```

## Lokal starten (PowerShell, Python 3.12+)

Beim ersten Klonen die lokale Konfiguration anlegen:

```powershell
Copy-Item .env.example .env
```

In diesem initialen Projekt ist `.env` bereits vorhanden. Vorhandene lokale Werte beim erneuten Einrichten beibehalten.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --reload
```

- API-Dokumentation: http://localhost:8000/docs
- Healthcheck: http://localhost:8000/health

## Mit Docker starten

Docker mit Compose muss installiert sein. `.env` wie oben anlegen, dann:

```powershell
docker compose up --build -d
docker compose logs -f backend
```

Stoppen:

```powershell
docker compose down
```

`BACKEND_PORT` steuert den lokalen Docker-Port. `CORS_ORIGINS` erwartet eine JSON-Liste.
Der Docker-Port ist für die lokale Entwicklung nur an `127.0.0.1` gebunden.

## Auf GitHub initialisieren

Im Projektordner ausführen:

```powershell
git init
git add .
git status
git commit -m "Initial project structure"
git branch -M main
git remote add origin https://github.com/DEIN-USERNAME/InvoiceOps-AI.git
git push -u origin main
```

Vorher ein leeres GitHub-Repository erstellen und die Remote-URL ersetzen.
`.env`, virtuelle Umgebungen und lokale Daten werden durch `.gitignore` ausgeschlossen.
Echte Schlüssel ausschließlich lokal in `.env` oder im Secret-Store der Zielumgebung hinterlegen.

## Nächste Schritte

- Frontend-Technologie auswählen und Oberfläche ergänzen.
- Rechnungsupload, Validierung und Verarbeitung implementieren.
- Datenbank und Authentifizierung ergänzen, bevor Rechnungen öffentlich zugänglich verarbeitet werden.
