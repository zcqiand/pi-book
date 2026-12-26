# Pi von den Grundlagen bis zur Praxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

„Pi von den Grundlagen bis zur Praxis“ ist ein Tutoriumsbuch über Terminal-KI-Coding-Agents, geschrieben auf Basis der eingefrorenen Version Pi 1.0.2 und ausgerichtet auf Engineering-Praxis: Mit Pi (der pi-CLI), einem MIT-lizenzierten, modellunabhängigen Werkzeug, als Träger folgt es der vollständigen Stufenleiter „Werkzeug nutzen → Werkzeug anpassen → Werkzeug einbetten“ – von der Installation und dem ersten Durchlauf über die Entwicklung von TypeScript-Erweiterungen und die Verteilung über packages bis zur Einbettung in eigene Systeme und CI über CLI / JSON-Ereignisstrom / RPC / SDK und schließlich zum abschließenden Projektpraxis-Teil auf zwei echten Next.js 15-Full-Stack-Repositories mit eingefrorenen Tags. Der Haupttext behandelt nur stabile Konzepte (Agent-Schleife, Sitzungsbaum, Erweiterungsmodell, SDK-Vertrag); veränderliche Installationsbefehle und UI-Details sind im Anhang gesammelt und als „Stand der eingefrorenen Pi-Version“ gekennzeichnet.

Das Buch umfasst 36 Kapitel in sechs Bänden: Band 1, Einstieg – Erstmals einen Terminal-Agent steuern (Denkmodell und Modellauswahl); Band 2, Alltag – Pi als Hauptwerkzeug nutzen (Interaktion, Prompts und Sitzungen: drei Fertigkeiten und zwei Praxisrunden); Band 3, Anpassung – Vom Nutzen zum Verändern (eigene Erweiterungspakete entwickeln und verteilen); Band 4, Automatisierung – Von der Kommandozeile zur Einbettung (zwei programmatische Kanäle, Skripterstellung und Einbettung, sowie die Sicherheitsgrenze im unbeaufsichtigten Betrieb); Band 5, Projektpraxis I – Full-Stack-Scheiben einer SaaS-Identitätsplattform (vertragsorientierte sechsschichtige Scheiben: Vertrag → Daten → Server → Frontend → Tests → Deployment); Band 6, Projektpraxis II – Laborverwaltungssystem im Angriff (Funktionsscheiben, repositoryübergreifende Zusammenarbeit, Fehlerbehebung, Leistungsbeobachtung, Abschluss mit einer Zwei-Repository-Rückschau und einem Workflow). Die 17 Praxiskapitel machen 47 % des Buchs aus. Sie müssen Pi nicht kennen: Grundkenntnisse in einer beliebigen Programmiersprache und der Umgang mit der Kommandozeile genügen, um zu beginnen; Entwickler, die bereits andere KI-Coding-Tools nutzen, können über die Übersicht der drei Werkzeugkategorien in Kapitel 1 einsteigen.

## Merkmale dieses Buchs

**Erstens: Eine offene, modellunabhängige Hauptlinie, keine Bindung an Anbieter.** Pi steht unter MIT-Lizenz und lässt sich auf Quellcode-Ebene erklären; Abonnements, API-Schlüssel und lokale Modelle sind alle anbindbar, 15+ Modellanbieter lassen sich frei wechseln, und das Manuskript hängt nicht am Produktveröffentlichungsrhythmus eines einzelnen Anbieters.

**Zweitens: Die vollständige Stufenleiter „nutzen → anpassen → einbetten“ in einem Durchgang.** Von der täglichen Nutzung über die Entwicklung von TypeScript-Erweiterungen und die Verteilung über packages bis zur Einbettung in Produktion und CI-Pipelines über vier Kanäle – CLI, JSON-Ereignisstrom, RPC und SDK – und das ohne Halt bei „nutzen können“.

**Drittens: Zwei echte Fall-Repositories ziehen sich durch das Buch – das Ziel ist kein kleines Demo-Werkzeug.** Die 17 Kapitel der zweiten Hälfte bearbeiten vertragsorientierte Scheiben, Deployment und repositoryübergreifende Problemlösung auf zwei Next.js 15-Full-Stack-Repositories mit eingefrorenen Tags; die Liefergegenstände jedes Kapitels landen auf prüfbaren Ports sowie Build- und Testläufen – klonen und starten.

**Viertens: Sicherheit wird als Disziplin gelehrt, und zwei Verteidigungslinien erhalten eigene Kapitel.** Pi läuft mit Host-Rechten und bietet keine Sandbox – Kapitel 10 etabliert den Vertrauensmechanismus im interaktiven Betrieb und die Abfangung gefährlicher Befehle, Kapitel 19 etabliert die Least-Privilege-Grenze für den unbeaufsichtigten Betrieb; von Tag eins an werden drei Disziplinen trainiert: Vertrauensbestätigung, Abfangen gefährlicher Befehle und Automatisierung mit minimalen Rechten.

**Fünftens: Allgemeine Grundlagen als Rückhalt – das Gelernte bleibt auch bei einem Werkzeugwechsel erhalten.** Das Buch beginnt mit einem Auswahlvergleich für Terminal-Agents (die Grenzen zwischen Agents, Vervollständigungswerkzeugen und Chat-Assistenten), sodass Sie auch dann eine vollständige Engineering-Methodik für Terminal-KI mitnehmen, wenn Ihre Wahl am Ende nicht auf Pi fällt.

**Sechstens: Jedes Kapitel ist liefergegenstandsorientiert, und die Angaben zur eingefrorenen Version sind nachvollziehbar.** Der Maßstab für „durchgearbeitet“ ist nicht „fertig gelesen“, sondern das Erreichen der Kapitelend-Liefergegenstände Punkt für Punkt; das Buch ist an die eingefrorene Version Pi 1.0.2 und die eingefrorenen Tags beider Repositories gebunden, und Code und Befehle jedes Kapitels geben Quell-Repository und Versionsbasis an – ausführbar, testbar, nachvollziehbar.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| lab-management-system-nextjs @ v0.3.87-20261004 | Laborverwaltungssystem auf Basis von Next.js 15 + TypeScript (Entwicklungsport 5201), das durchgängige Projekt in Band 6: Funktionsscheiben, Schema-Änderungsketten, Verknüpfung von Terminmodul und Ressourcenverwaltung, repositoryübergreifende Zusammenarbeit, komplexe Fehlerbehebung, Leistungsbeobachtung langsamer Abfragen und Engineering-Verankerung |
| saas-identity-platform-nextjs @ v0.7.70-20261004 | SaaS-Plattform für Mandantenfähigkeit und mehrere Apps auf Basis von Next.js 15 / App Router + TypeScript (Port 5101), das durchgängige Projekt in Band 5: vertragsorientierte sechsschichtige Full-Stack-Scheiben – openapi-Vertragsänderungen und Client-Generierung, drizzle-Datenschicht, Server-Endpunkte, react-query-Frontend-Anbindung, Test- und Cross-Review-Verteidigungslinie, Deployment und Smoke-Tests |

> Die begleitenden Fall-Repositories sind echte, eigenständig ausführbare Projekte, jeweils mit eingefrorenem Tag veröffentlicht und an die Kapitel des Manuskripts gebunden; klonen, auf den passenden Tag wechseln und kapitelweise mitvollziehen. Die Repository-Adressen werden in den weiteren Ressourcen des Buchs veröffentlicht.

## Zu den Codelistings

Alle Codelistings dieses Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Titelblöcken "代码清单 N-M" (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
# Pi selbst installieren (Node.js >= 22.19; alle Praxistests im Buch sind an Pi 1.0.2 gebunden, Kapitel 2 enthält einen eigenen Abschnitt zur Plattformanpassung)
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
# Drei Optionen für die Modellanbindung: Abonnement / API-Schlüssel / lokales Modell (Anbindung und Auswahl von 15+ Anbietern in Kapitel 4)
# Anforderungen an die Fallbände (Kapitel 20-36): Node.js, Git, PostgreSQL
node --version
git --version
psql --version
# Die beiden Fall-Repositories klonen und auf die eingefrorenen Tags wechseln (Repository-Adressen werden in den weiteren Ressourcen des Buchs veröffentlicht)
cd saas-identity-platform-nextjs
git checkout v0.7.70-20261004
npm ci
npm run dev
# Im Browser http://localhost:5101 öffnen (lab-management-system-nextjs verwendet 5201)
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单33-*   # Kapitel 1-33, insgesamt 49 Listing-Dateien (benannt als 「代码清单N-M_ 描述.扩展名」, d. h. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
