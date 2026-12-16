# sdoku-co2 – Softwaredokumentation zum Emissions-Monitoring von Webseiten

Referenz- und Prüfungsprojekt – Technische Redaktion (IHK)

Softwaredokumentation zur Integration eines Tools zur Emissionsmessung für Webseiten mit [co2.js](https://github.com/thegreenwebfoundation/co2.js) (The Green Web Foundation).

> Status: **In Arbeit** – erste Version der Dokumentation unter [docs.refactorgreen.com](https://docs.refactorgreen.com/)

Topics: antora, co2, sustainability, technical-writing, green-web, documentation

## Was ist das?

Zwei Deliverables nach **ISO/IEC/IEEE 26514** (Design and development of information for users):

1. **Konzeptpapier** – legt Vorgehen, Zielgruppen, Informationsbedarf und Struktur der Dokumentation fest
2. **Integration & UI-Dokumentation** – beschreibt die Einbindung von co2.js in den Code einer Webseite (Ist-Messung + laufendes Monitoring, clientseitig und datenschutzkonform) samt Benutzeroberflächen-Dokumentation

## Warum?

- Emissionswerte einer Webseite ermitteln
- Möglichkeiten der Emissionsreduzierung ableiten und umsetzen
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

Erstellt als Referenzprojekt im Rahmen der Fortbildung **Technische Redaktion (TecDoc, IHK)** im Praktikumsumfeld einer Digitalagentur in Hamburg. Die Dokumentation ist mit **Antora** gebaut (Docs-as-Code: AsciiDoc + Git + CI/CD).

Kontakt: info@refactorgreen.com

---

*Diese README ist Teil des Projekts sdoku-co2.*
*Lizenz: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) – © 2026 C. Kramer*
