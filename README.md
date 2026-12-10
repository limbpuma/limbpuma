<p align="center">
  <img src="assets/banner-v2.svg" alt="Limber Martinez — Fachinformatiker Anwendungsentwicklung (IHK 2026). Anwendungsbetreuung, ERP und Webanwendungen, über 10 Jahre Logistik." width="100%">
</p>

<p align="center">
  <a href="https://limbermartinez.com"><img alt="Website" src="https://img.shields.io/badge/limbermartinez.com-117C66?style=flat-square&logo=astro&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/limber-martinez-developer"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-21262E?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:contact@limbermartinez.com"><img alt="E-Mail" src="https://img.shields.io/badge/contact%40limbermartinez.com-21262E?style=flat-square&logo=maildotru&logoColor=white"></a>
  <img alt="Standort" src="https://img.shields.io/badge/Dortmund%20%C2%B7%20NRW-F7F6F3?style=flat-square&labelColor=F7F6F3&color=F7F6F3&logoColor=21262E&logo=googlemaps">
</p>

Ich bin **Fachinformatiker für Anwendungsentwicklung** (IHK Dortmund, Abschluss Juni 2026) und baue Webanwendungen und Backends für echte Betriebe — vom ersten Gespräch über Design und Code bis zum Betrieb auf einem eigenen Linux-Server. KI setze ich dort ein, wo sie einen Prozess wirklich abkürzt, und sonst nicht.

> **Offen für:** Anwendungsbetreuung · ERP-Support · IT-Betrieb & Support · Anwendungsentwicklung — Dortmund/NRW (hybrid oder vor Ort) sowie remote. **Verfügbar zum nächstmöglichen Zeitpunkt.**

---

## Projekte für lokale Betriebe

Websites für echte Betriebe, mit Impressum und Datenschutz. Zwei sind online, zwei sind derzeit in Wartung.

| Projekt | Was ich gebaut habe | Stack | Live |
|---|---|---|---|
| **gestoria24.de** — Gestoría in Deutschland | Dreisprachige Landing (ES/DE/EN) + Python-Backend: Lead-API, automatisches E-Mail-Einlesen und -Verarbeitung, privates CRM. Infra auf Hetzner (DE) mit Docker, Caddy und verschlüsselten Backups. | Astro · Django · PostgreSQL · Docker · Caddy | derzeit in Wartung |
| **Seguros Martínez** — Versicherungsmakler (§ 34d) | Editoriale, mehrsprachige Website; SMTP-Anbindung an das bestehende Kunden-Backend (kein eigenes Backend nötig); kompletter Hosting- und Domain-Umzug inkl. DNS; Compliance-Texte. | Astro · SMTP · DNS · Hetzner | derzeit in Wartung |
| **Steinofen Pizza Scharnhorst** — Pizzeria, Dortmund | Speisekarte mit Preisen und Allergenen, „Meine Liste", Event-Anfrage, Karte; Google-Business-Profil für lokales SEO; Deployment und Wartung auf eigenem VPS. | Astro · WebP · VPS | [steinofenpizza-scharnhorst.de](https://steinofenpizza-scharnhorst.de) |
| **Express Döner Scharnhorst** — Restaurant, Dortmund | Mobile-first Website, Datenaufbereitung, Google-Business-Profil verifiziert; DNS, Deployment, DSGVO-Texte ohne Tracking-Cookies. | Astro · WebP · VPS | [express-doener-scharnhorst.de](https://express-doener-scharnhorst.de) |

<sub>Der Quellcode dieser Projekte gehört den Auftraggebern und ist deshalb nicht öffentlich. Details und Screenshots: [limbermartinez.com/projekte](https://limbermartinez.com/projekte)</sub>

---

## Aus dem Lager in die Software

Über zehn Jahre habe ich bei Amazon Logistik in Werne gearbeitet. Daher kenne ich die Abläufe, für die betriebliche Software gebaut wird.

[**Schichtplan-Kiosk**](https://schichtplan-demo.limbermartinez.com): Mitarbeitende sehen ihren Schichtplan per Personalnummer in Sekunden, die Planung bleibt in der bestehenden Excel-Datei. .NET, C#, SQLite. Die Demo läuft mit erfundenen Daten.

Im Praktikum habe ich ERP-Module in Odoo 18 weiterentwickelt, SQL-Datenbanken gepflegt und Fehler mit Lösungsweg in Redmine dokumentiert.

---

## So arbeite ich

Problem und Ziel klären → Anforderungen festlegen → technische Spezifikation → Umsetzung mit Claude Code → Tests → Veröffentlichung.

Beispiel dafür ist der Schichtplan-Kiosk. Kleine Projekte zum Lernen: ein Sprachtrainer mit Bewertung der Aussprache (Go, SQLite, Azure Speech) und eine Textsuche in Fachbüchern (Python, SQLite).

---

## Betrieb: eigener Linux-Server

Die beiden Restaurant-Websites und meine Demos laufen auf einem Ubuntu-VPS, den ich seit über einem Jahr mit Unterstützung von KI (Claude Code) betreibe.

| Bereich | Was läuft |
|---|---|
| Deployment | Docker Compose pro Anwendung, Reverse Proxy mit automatischem TLS, getrennte Netzwerke, keine offenen Datenbank-Ports |
| Verlässlichkeit | Health-Checks, Uptime-Monitoring, dokumentierte Runbooks für Deploy und Rollback |
| Datensicherung | Regelmäßige Backups **mit Wiederherstellungstests** — ein Backup zählt erst, wenn der Restore funktioniert |
| Härtung | fail2ban gegen Brute-Force, automatische Sicherheitsupdates, Secrets ausschließlich in `.env`, keine privilegierten Container |

---

## KI in meinen Projekten

[**Pizza Food**](https://food-pizza.limbermartinez.com) ist eine vollständige Bestellplattform (Speisekarte, Warenkorb, Kasse, Backoffice, Tischbestellung per QR), online als Demo. Getestet mit Vitest, Playwright, Pa11y (Barrierefreiheit) und Lighthouse (Ladezeit). Darin steckt ein **KI-Bestellassistent**, der den Wunsch des Kunden in eine Suche in der Speisekarte übersetzt. Er ist gegen Manipulation und Überlastung geschützt; das Modell kommt von Mistral (EU).

Mit festen Testfällen geprüft: 16 von 17 bestanden, alle Angriffsfälle abgewehrt. Zum [Risikobericht](https://limbermartinez.com/projekte/kai-landing).

---

## Werkzeuge

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Astro" src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="LLM-Integration" src="https://img.shields.io/badge/LLM--Integration-117C66?style=flat-square">
</p>

**Ausbildung & Nachweise:** Umschulung Fachinformatiker Anwendungsentwicklung, BFW Dortmund (2024–2026, IHK-Prüfung bestanden) · Betriebspraktikum ERP & Backend bei Labor-B, Dortmund (Odoo 18/Python, Laravel, Statamic; Scrum) · Microsoft Azure AI-900

**Sprachen:** Deutsch (Ausbildung und IHK-Prüfung auf Deutsch) · Español (Muttersprache) · English (Grundkenntnisse, Dokumentation)

<p align="center"><sub>Slate &amp; Teal · <a href="https://limbermartinez.com">limbermartinez.com</a></sub></p>
