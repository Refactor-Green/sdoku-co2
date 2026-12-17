# sdoku-co2

[![Build & Deploy](https://github.com/refactorgreen/sdoku-co2/actions/workflows/build-deploy.yml/badge.svg)](https://github.com/refactorgreen/sdoku-co2/actions/workflows/build-deploy.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Standard: ISO/IEC/IEEE 26514](https://img.shields.io/badge/Standard-ISO%2FIEC%2FIEEE_26514-6d4aff.svg)](https://www.iso.org/standard/78915.html)

**Softwaredokumentation eines CO₂-optimierenden Website-Refactorings**

---

## Über das Projekt

Diese Umsetzung ist eine Softwaredokumentation nach ISO/IEC/IEEE 26514 (*Design and development of information for users*) mit Bezug zur DSGVO und zur Richtlinie (EU) 2024/825 (EmpCo – Schutz vor unlauteren Praktiken und irreführenden Umweltbehauptungen).

### Deliverables

1. **Konzeptpapier** – legt Vorgehen, Zielgruppen, Informationsbedarf und Struktur der Dokumentation fest.
2. **Integration & UI-Dokumentation** – beschreibt die Einbindung von co2.js (The Green Web Foundation) in den Code einer Webseite: Ist-Messung und laufendes Monitoring, clientseitig und datenschutzkonform, einschließlich Benutzeroberflächen-Dokumentation.

### Zielgruppe

Informationsentwickler:innen und Technische Redakteur:innen.

**Status:** In Arbeit – erste Version unter [docs.refactorgreen.com](https://docs.refactorgreen.com)

**Topics:** antora · digital sustainability · carbon emission measurement · green-web · technical writing · software documentation · design and development of information for users

---

## Warum?

- Digitale Emissionswerte am Fallbeispiel einer Webseite
- Möglichkeiten der Emissionsreduzierung ableiten und umsetzen
- Transparenz: aktuelle Emissionswerte sichtbar für Nutzer:innen und Entwickler:innen
- Datensouveränität durch rein clientseitige Berechnung

---

## Repository-Struktur

```
sdoku-co2/
├── antora-playbook.yml     # Antora-Konfiguration
├── modules/                # Antora-Modul(e)
│   └── ROOT/pages/         # AsciiDoc-Quelltext der Doku
├── .github/workflows/      # GitHub Action: Build + Deploy zu Pages
└── README.md
```

---

## Bauen und lokal ansehen

```bash
npx antora generate antora-playbook.yml
# Ausgabe in build/ – index.html im Browser öffnen
```

## Veröffentlichung

Automatischer Build und Deployment via GitHub Actions → GitHub Pages → [docs.refactorgreen.com](https://docs.refactorgreen.com)

---

## Über diese Arbeit

Die Grundlage der Prüfung zur Technischen Redaktion/Kommunikation (TecDoc, IHK) ist die Erstellung eines Informationsprodukts. Diese Softwaredokumentation entstand als mein Referenzprojekt dazu, im Praktikumsumfeld einer Digitalagentur in Hamburg. Sie ist mit Antora gebaut (Docs-as-Code: AsciiDoc + Git + CI/CD).

---

**Kontakt:** info@refactorgreen.com

Diese README ist Teil des Projekts **sdoku-co2**.
**Lizenz:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) – © 2026 C. Kramer
