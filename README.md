<p align="center">
  <img src="assets/banner-v2.svg" alt="Limber Martinez — Fachinformatiker Anwendungsentwicklung (IHK 2026). Software mit Claude Code: geplant, getestet, betrieben." width="100%">
</p>

<p align="center">
  <a href="https://limbermartinez.com"><img alt="Website" src="https://img.shields.io/badge/limbermartinez.com-117C66?style=flat-square&logo=astro&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/limber-martinez-developer"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-21262E?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:contact@limbermartinez.com"><img alt="E-Mail" src="https://img.shields.io/badge/contact%40limbermartinez.com-21262E?style=flat-square&logo=maildotru&logoColor=white"></a>
  <img alt="Standort" src="https://img.shields.io/badge/Dortmund%20%C2%B7%20NRW-F7F6F3?style=flat-square&labelColor=F7F6F3&color=F7F6F3&logoColor=21262E&logo=googlemaps">
</p>

Ich bin **Fachinformatiker für Anwendungsentwicklung** (IHK Dortmund, Abschluss Juni 2026) und entwickle Software mit KI-Agenten. Seit Mitte 2025 arbeite ich mit **Claude Code** — und verantworte das Ergebnis: Ich kläre das Problem, schreibe die Spezifikation, prüfe und teste den Code und betreibe die Anwendungen auf meinem eigenen Linux-Server.

> **Offen für:** Softwareentwicklung · Anwendungsentwicklung · KI-gestützte Entwicklung · ERP-Entwicklung — Dortmund/NRW (hybrid oder vor Ort) sowie remote. **Verfügbar zum nächstmöglichen Zeitpunkt.**

---

## So arbeite ich mit Claude Code

Bevor Claude Code eine Zeile schreibt, steht fest, was gebaut wird und wie ich prüfe, dass es stimmt. Jede Phase endet mit einer Entscheidung: weiter, anpassen oder stoppen.

1. **Ziel klären** — welches Problem, was soll sich messbar verbessern.
2. **Anforderungen** — in einfachen Sätzen, jeweils mit einem Beispiel. Etwa: „Ein Termin darf nicht in der Vergangenheit liegen."
3. **Spezifikation** — welche Dateien sich ändern und welcher Test zeigt, dass jede Anforderung erfüllt ist.
4. **Umsetzen mit Claude Code** — auf einem eigenen Git-Branch, der Test zuerst; den Code lese ich, bevor ich ihn übernehme.
5. **Testen** — eine Pipeline prüft jede Änderung: Playwright, Pa11y und axe (Barrierefreiheit), Lighthouse (Ladezeit), Semgrep (Sicherheit). Dazu baue ich absichtlich einen Fehler ein: Bemerkt ihn kein Test, fehlt einer.
6. **Vorschau und Veröffentlichung** — erst lokal, dann auf meinen Linux-Server. Ändert sich danach noch etwas, kommt es zuerst in die Anforderungen und dann in den Code.

---

## Projekte für lokale Betriebe

Websites für echte Betriebe in Dortmund, mit Impressum und Datenschutz. Alle sind online.

| Projekt | Was ich gebaut habe | Stack | Live |
|---|---|---|---|
| **Steinofen Pizza Scharnhorst** — Pizzeria, Dortmund | Speisekarte mit Preisen und Allergenen, „Meine Liste", Event-Anfrage, Karte; Google-Business-Profil für lokales SEO; Deployment und Wartung auf eigenem VPS. | Astro · WebP · VPS | [steinofenpizza-scharnhorst.de](https://steinofenpizza-scharnhorst.de) |
| **Express Döner Scharnhorst** — Restaurant, Dortmund | Mobile-first Website, Datenaufbereitung, Google-Business-Profil verifiziert; DNS, Deployment, DSGVO-Texte ohne Tracking-Cookies. | Astro · WebP · VPS | [express-doener-scharnhorst.de](https://express-doener-scharnhorst.de) |
| **Integra Pflegedienst** — Pflegedienst, Dortmund | Redesign der Website: Kontaktformular mit PHP ohne Datenspeicherung, geprüft auf Barrierefreiheit (axe und Screenreader NVDA), Umzug auf dem bestehenden Hosting. | Astro · PHP | [pflegedienst-integra.de](https://pflegedienst-integra.de) |

<sub>Der Quellcode dieser Projekte gehört den Auftraggebern und ist deshalb nicht öffentlich. Details und Screenshots: [limbermartinez.com/projekte](https://limbermartinez.com/projekte)</sub>

---

## ERP und Abläufe im Betrieb

Im Praktikum habe ich ERP-Module in Odoo 18 weiterentwickelt (Python, XML), SQL-Datenbanken gepflegt und Fehler mit Lösungsweg in Redmine dokumentiert.

[**Schichtplan-Kiosk**](https://schichtplan-demo.limbermartinez.com): Mitarbeitende sehen ihren Schichtplan per Personalnummer in Sekunden, die Planung bleibt in der bestehenden Excel-Datei. .NET, C#, SQLite. Die Demo läuft mit erfundenen Daten.

<sub>Davor: 2013–2024 Logistik bei Amazon in Werne — dort habe ich gelernt, wie Abläufe und Systeme im Betrieb zusammenspielen.</sub>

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

Wie ich den Assistenten getestet habe und was noch offen ist, steht im [Risikobericht](https://limbermartinez.com/projekte/kai-landing).

---

## Werkzeuge

<p>
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Astro" src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="Odoo" src="https://img.shields.io/badge/Odoo%2018-714B67?style=flat-square&logo=odoo&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="LLM-Integration" src="https://img.shields.io/badge/LLM--Integration-117C66?style=flat-square">
</p>

**Ausbildung & Nachweise:** Umschulung Fachinformatiker Anwendungsentwicklung, BFW Dortmund (2024–2026, IHK-Prüfung bestanden) · Betriebspraktikum ERP & Backend bei Labor-B, Dortmund (Odoo 18/Python, Laravel, Statamic; Scrum) · Microsoft Azure AI-900

**Sprachen:** Deutsch (Ausbildung und IHK-Prüfung auf Deutsch) · Español (Muttersprache) · English (Grundkenntnisse, Dokumentation)

<p align="center"><sub>Slate &amp; Teal · <a href="https://limbermartinez.com">limbermartinez.com</a></sub></p>
