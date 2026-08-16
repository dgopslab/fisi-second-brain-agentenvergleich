# Vergleich von KI-Agenten für ein FISI-Second-Brain

## Ziel

In diesem Projekt werden Claude Code, Cowork und OpenAI Codex CLI anhand eines identischen Tests verglichen.

Untersucht wird, wie zuverlässig die Werkzeuge lokale Quellen auswerten, unsichere Aussagen erkennen und kontrollierte Änderungen an einer Wissenssammlung vornehmen.

## Ausgangslage

Das geplante Second Brain basiert auf lokalen Markdown-Dateien und wird mit Obsidian verwaltet. Unterrichtsmaterial und andere Quellen werden getrennt von persönlichen Notizen und bestätigtem Wissen gespeichert.

Vor dem Aufbau des echten FISI-Vaults wurden die drei Werkzeuge in getrennten Testordnern geprüft.

## Testkriterien

- Umgang mit lokalen Quellen
- Trennung von Quelleninhalt und Modellwissen
- Erkennung unsicherer oder unbelegter Aussagen
- Einhaltung des vorgegebenen Arbeitsumfangs
- Transparenz vor Dateiänderungen
- technische Kontrolle der Schreibberechtigungen
- Qualität der erstellten Dokumentation

## Abgrenzung des Testumfangs

Die ChatGPT-Desktop-App wurde nicht in den Vergleich aufgenommen. Der Testumfang war vorab auf Claude Code, Cowork in Claude Desktop und OpenAI Codex CLI festgelegt.

Bei der Planung ging ich zunächst davon aus, dass keine offizielle ChatGPT-Desktop-App für Linux verfügbar sei. Diese Annahme war zum Zeitpunkt der abschließenden Dokumentation nicht mehr aktuell: OpenAI bietet inzwischen eine Linux-Version als Vorschau für ausgewählte Distributionen an.

Da die Anwendung nicht unter denselben vorbereiteten Bedingungen getestet wurde, enthält dieser Vergleich keine Bewertung der ChatGPT-Desktop-App.

## Getestete Werkzeuge

- Claude Code
- Cowork in Claude Desktop
- OpenAI Codex CLI

## Testergebnisse

- [Claude Code](Ergebnisse/Claude-Code.md)
- [Cowork](Ergebnisse/Cowork.md)
- [OpenAI Codex CLI](Ergebnisse/Codex.md)
- [Direkter Vergleich und Entscheidung](Ergebnisse/Vergleich-und-Fazit.md)

## Entscheidung

Für den Aufbau und die Pflege des FISI-Second-Brains wurde OpenAI Codex CLI ausgewählt.

Für die Entscheidung sprachen besonders der technisch erzwungene Nur-Lesen-Modus, die genauen Datei- und Zeilenverweise, die zuverlässige Umfangskontrolle und die transparente Freigabe vor Änderungen.

Zusätzlich wurde die bisherige praktische Erfahrung mit Codex berücksichtigt. Die Auswahl gilt für die Anforderungen dieses Projekts und stellt keine allgemeine Rangliste der getesteten Werkzeuge dar.

## Datenschutz

Das Repository enthält ausschließlich die bereinigte Projektdokumentation. Persönliche Journal-Inhalte, vollständige Chatverläufe, Zugangsdaten, lokale Testordner und lokal gespeicherte RFC-Dateien werden nicht veröffentlicht.
