# Match Arena Handbuch

Deutschsprachiges Handbuch zum Match-3-Duell „Handbuch-Duell“ – Regeln, Steuerung, Strategie und Technik, mit spielbarer Version direkt in der Dokumentation.

Online lesen: https://match-arena.readthedocs.io/

## Lokal bauen

```bash
pip install -r requirements.txt
mkdocs serve
```

## Aufbau

- `docs/` – Markdown-Seiten des Handbuchs
- `docs/assets/js/bonbon-duell.js` – die Match-3-Engine (reines JavaScript)
- `docs/assets/css/handbuch.css` – Stil für Handbuch und Spielbrett
- `overrides/main.html` – zusätzliche Meta-Angaben (Open Graph, strukturierte Daten)

Unabhängiges Fanprojekt. „Match Arena“ ist ein Spiel von PecPoc Games.
