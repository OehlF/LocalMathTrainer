# LocalMathTrainer

Statische HTML-Seiten für Kopfrechen-Übungen, gedacht für das Hosting in openHAB.

- `main.html` – Startseite mit Links
- `AddSubTrainer.html` – Addition/Subtraktion
- `config.html` – erzeugt die `config.json`
- `config.json` – Einstellungen (`operation`: `add`/`sub`/`both`, `carry`: `none`/`with`/`mixed`, `min`, `max`, `decimals`, `count`)

## In openHAB hosten

1. Alle Dateien in den Ordner `conf/html/LocalMathTrainer/` kopieren (apt: `/etc/openhab/html/`, Docker: `/openhab/conf/html/`).
2. Aufruf: `http://<openhab-ip>:8080/static/LocalMathTrainer/main.html`

## Konfiguration ändern

`config.html` öffnen, Werte einstellen, `config.json` herunterladen und die Datei im Ordner ersetzen.
Ohne gültige `config.json` gelten die Defaults (Addition und Subtraktion, ohne Übertrag, 0–100, 0 Nachkommastellen, 20 Fragen).
Ergebnisse und Operanden liegen immer im Bereich Minimal- bis Maximalwert.
