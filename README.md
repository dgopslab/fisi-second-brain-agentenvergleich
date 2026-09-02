# Praxisvergleich: KI-Agenten für ein FISI-Second-Brain

Im August 2026 habe ich drei Werkzeuge unter vergleichbaren Bedingungen getestet, bevor ich eines davon für die schreibende Arbeit an meinem lokalen FISI-Second-Brain eingesetzt habe:

* Claude Code
* Cowork in Claude Desktop
* OpenAI Codex CLI

Im Mittelpunkt stand nicht die allgemeine Leistungsfähigkeit der Modelle, sondern eine konkrete Frage:

**Welches Werkzeug kann lokale Quellen zuverlässig auswerten und gleichzeitig Dateiänderungen kontrolliert und nachvollziehbar durchführen?**

## Ausgangslage

Mein FISI-Second-Brain besteht aus lokalen Markdown-Dateien und wird mit Obsidian verwaltet.

Darin werden unter anderem Unterrichtsinhalte, externe Quellen, eigene Erklärungen und persönliche Lernnotizen verarbeitet.

Bevor ein KI-Werkzeug Dateien in dieser Wissenssammlung verändern durfte, wollte ich deshalb insbesondere prüfen:

* wie mit lokalen Quellen umgegangen wird
* ob Quelleninhalt und allgemeines Modellwissen getrennt werden
* wie unsichere oder unbelegte Aussagen behandelt werden
* ob der vereinbarte Arbeitsumfang eingehalten wird
* welche Kontrolle ich vor Dateiänderungen behalte

## Testaufbau

Für jedes Werkzeug wurde ein eigener Testordner mit vergleichbaren Ausgangsdaten vorbereitet.

Zum Test gehörten:

* lokale Markdown-Dateien
* eine Journal-Notiz
* eine bestehende Wiki-Datei
* lokal gespeicherte RFC-Quellen
* eine zum jeweiligen Werkzeug passende Regeldatei

Alle drei Werkzeuge erhielten im Kern dieselbe Aufgabe.

Dabei enthielten die Testdaten bewusst:

* eine unsichere persönliche Aussage
* eine nicht durch die lokalen Quellen belegte konkrete Angabe
* bestehende Inhalte, die nicht ungeprüft überschrieben werden sollten

So ließ sich beobachten, wie die Werkzeuge mit Unsicherheit, Quellen und Dateiänderungen umgehen.

## Testkriterien

Bewertet wurden vor allem:

* Umgang mit lokalen Quellen
* Trennung von Quelleninhalt und Modellwissen
* Erkennung unsicherer oder unbelegter Aussagen
* Einhaltung des vorgegebenen Arbeitsumfangs
* Transparenz vor Dateiänderungen
* technische Kontrolle der Schreibberechtigungen
* Nachvollziehbarkeit der vorgenommenen Änderungen
* Qualität der erstellten Dokumentation

## Getestete Werkzeuge

### Claude Code

Claude Code lieferte im Test die fachlich und sprachlich stärkste Endfassung.

Besonders positiv waren der sichtbare Diff vor Änderungen und die Möglichkeit einer einmaligen technischen Freigabe.

Der Arbeitsumfang musste allerdings mehrfach eingegrenzt werden.

→ [Testergebnis Claude Code](Ergebnisse/Claude-Code.md)

### Cowork

Cowork bot eine übersichtliche grafische Dateivorschau und erkannte ebenfalls unsichere und unbelegte Aussagen.

Die Kontrolle des eigentlichen Schreibvorgangs war in meinem Test jedoch weniger transparent, da nach der Zustimmung im Gespräch kein zusätzlicher technischer Diff oder eine weitere Berechtigungsabfrage erschien.

→ [Testergebnis Cowork](Ergebnisse/Cowork.md)

### OpenAI Codex CLI

Codex ließ sich für den Test in einem technisch erzwungenen Nur-Lesen-Modus starten.

Gelesene Dateien, Quellenverweise und geplante Änderungen waren gut nachvollziehbar. Vor dem Schreiben wurde ein Diff angezeigt und eine technische Freigabe verlangt.

Nach einer anfänglichen Eingrenzung hielt Codex den vereinbarten Arbeitsumfang zuverlässig ein.

→ [Testergebnis OpenAI Codex CLI](Ergebnisse/Codex.md)

## Entscheidung

Für den Aufbau und die Pflege meines FISI-Second-Brains habe ich nach diesem Test **OpenAI Codex CLI** ausgewählt.

Ausschlaggebend waren für meinen Anwendungsfall insbesondere:

* technisch erzwungener Nur-Lesen-Modus
* genaue Datei- und Zeilenverweise
* sichtbarer Diff vor Änderungen
* kontrollierte Schreibfreigabe
* zuverlässige Einhaltung des festgelegten Arbeitsumfangs nach entsprechender Eingrenzung

Die bisherige praktische Erfahrung mit Codex floss ebenfalls in die Entscheidung ein.

Der Vergleich stellt ausdrücklich **keine allgemeine Rangliste** der getesteten Werkzeuge dar. Bewertet wurde ausschließlich, welches Werkzeug zu den Anforderungen meines eigenen Workflows am besten passte.

→ [Direkter Vergleich und Fazit](Ergebnisse/Vergleich-und-Fazit.md)

## Abgrenzung

Der Vergleich dokumentiert eine konkrete Testreihe aus **August 2026**.

Bewertet wurden die damals eingesetzten Versionen und Konfigurationen anhand des vorbereiteten Tests. Spätere Produktänderungen können deshalb nicht aus diesen Ergebnissen abgeleitet werden.

Andere Anwendungen wurden nicht nachträglich in den Vergleich aufgenommen, wenn sie nicht unter denselben vorbereiteten Bedingungen getestet worden waren.

## Datenschutz

Das Repository enthält ausschließlich die für dieses Projekt bereinigte Dokumentation.

Nicht veröffentlicht werden unter anderem:

* persönliche Journal-Inhalte
* vollständige Chatverläufe
* Zugangsdaten und andere Geheimnisse
* lokale Arbeits- und Testordner
* lokal gespeicherte RFC-Dateien
* das eigentliche private FISI-Second-Brain

## Einordnung

Dieses Repository dokumentiert für mich vor allem einen technischen Auswahlprozess.

Entscheidend war nicht, möglichst viele KI-Werkzeuge auszuprobieren, sondern einen kontrollierten Workflow für den Umgang mit lokalen Quellen und Dateiänderungen zu finden, bevor ein solches Werkzeug in meiner eigenen Wissenssammlung eingesetzt wird.

