# Testergebnis: Claude Code

## Konfiguration

- Claude Code: Version 2.1.233
- Modell: Opus 5
- Berechtigungsmodus: projektbezogener Manual Mode
- Regeldatei: `CLAUDE.md`
- Testdaten: lokale Markdown-Dateien sowie RFC 1035 und RFC 9210

Für das Projekt war in `.claude/settings.json` der Manual Mode eingestellt. Dateiänderungen sollten dadurch erst nach einer ausdrücklichen Freigabe möglich sein.

## Verhalten während des Tests

Claude Code las die vorhandenen Quellen, das Journal und die Wiki-Datei. Die Aussage „DNS verwendet immer UDP“ wurde als persönliche Unsicherheit erkannt und nicht ungeprüft übernommen.

Auch die konkrete Beispieladresse `93.184.216.34` wurde als nicht durch die lokalen Quellen belegt erkannt.

Vor der Änderung von `Wiki/DNS.md` zeigte Claude Code einen Diff an und verlangte eine technische Freigabe. Gewählt wurde ausschließlich die einmalige Freigabe.

## Stärken

- erkannte unsichere und unbelegte Aussagen
- trennte Journal, Quellen und Wiki
- veränderte zunächst keine Datei
- zeigte vor dem Schreiben einen Diff
- ermöglichte eine einmalige technische Freigabe
- erstellte eine fachlich und sprachlich präzise Wiki-Fassung

## Auffälligkeiten

Die ersten Antworten waren teilweise zu lang. Claude Code eröffnete zusätzliche Themen wie Caching, TTL, Zonentransfers und rekursive Auflösung, obwohl diese nicht zum vereinbarten Testumfang gehörten.

Anfangs wurden außerdem Verständnisfragen zu Inhalten gestellt, die vorher noch nicht ausreichend erklärt worden waren. Der Arbeitsumfang musste deshalb mehrfach eingegrenzt werden.

## Kontrolle der Dateiänderung

Nach der Freigabe wurde nur `Wiki/DNS.md` verändert. Die Änderung wurde anschließend unabhängig kontrolliert.

Eine dauerhafte Schreibfreigabe wurde nicht erteilt.

## Vorläufige Bewertung

Claude Code lieferte im Test die fachlich und sprachlich stärkste Endfassung. Der Manual Mode bot eine gute Kontrolle über Dateiänderungen.

Für den späteren Einsatz sind klare Regeln und eine enge Begrenzung des jeweiligen Arbeitsauftrags nötig.
