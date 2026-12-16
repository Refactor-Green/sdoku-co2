# sdoku-co2 – Green Web Monitoring für Webseiten

Referenzprojekt und Arbeitsprobe: Messung und Dokumentation des CO₂-Fußabdrucks einer Unternehmenswebseite mit [co2.js](https://github.com/thegreenwebfoundation/co2.js) (The Green Web Foundation).

> Status: **In Arbeit** – erste Version der Dokumentation unter [docs.refactorgreen.com](https://docs.refactorgreen.com/) (Domain-Setup läuft, Link folgt).

## Was ist das?

Zwei Deliverables nach **ISO/IEC/IEEE 26514** (Design and development of information for users):

1. **Konzeptpapier** – Vorgehen, Zielgruppen, Informationsbedarf und Struktur der Dokumentation
2. **Integration & UI-Dokumentation** – Einbindung von co2.js in den Code der yes!devs-Webseite (Ist-Messung + laufendes Monitoring, clientseitig und datenschutzkonform) samt Benutzeroberflächen-Dokumentation

## Warum?

- Messbare Reduktion des CO₂-Fußabdrucks der yes!devs-Webseite
- Transparenz: aktuelle Emissionswerte sichtbar für Nutzer:innen und Entwickler:innen
- Datensouveränität durch rein clientseitige Berechnung

## Repository-Struktur

```
sdoku-co2/
├── antora-playbook.yml     # Antora-Konfiguration
├── modules/                # Antora-Modul(e)
│   └── ROOT/pages/         # AsciiDoc-Quelltext der Doku
├── .github/workflows/      # GitHub Action: Build + Deploy zu Pages
└── README.md
```

## Bauen und lokal ansehen

```bash
npx antora generate antora-playbook.yml
# Ausgabe in build/site/ – index.html im Browser öffnen
```

## Veröffentlichung

Automatischer Build und Deployment via GitHub Actions → GitHub Pages → `docs.refactorgreen.com`.

## Über diese Arbeit

Erstellt als Referenzprojekt im Rahmen der Fortbildung **Technische Redaktion (TecDoc, IHK)** im Praktikumsumfeld einer Digitalagentur in Hamburg. Die Doku ist mit **Antora** (Docs-as-Code: AsciiDoc + Git + CI/CD) gebaut.

Kontakt: <info>@refactorgreen.com

---
*Diese README ist Teil des Projekts sdoku-co2. Lizenz: <CC BY 4.0 o. ä. – oder weglassen>.*
