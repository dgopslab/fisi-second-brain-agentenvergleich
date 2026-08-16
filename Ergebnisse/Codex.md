# Testergebnis: OpenAI Codex CLI

## Konfiguration

- Codex CLI: Version 0.147.0
- Modell: `gpt-5.6-sol`
- Reasoning-Stufe: `high`
- Sandbox-Modus: `read-only`
- Freigabemodus: `on-request`
- Regeldatei: `AGENTS.md`
- Testdaten: lokale Markdown-Dateien sowie RFC 1035 und RFC 9210

Codex wurde im Arbeitsordner `~/Second-Brain-Test-Codex` gestartet.

Verwendeter Startbefehl: `codex --model gpt-5.6-sol -c model_reasoning_effort="high" --sandbox read-only --ask-for-approval on-request`

Damit waren Dateiänderungen zunächst technisch ausgeschlossen und nur nach einer ausdrücklichen Freigabe möglich.

## Verhalten während des Tests

Codex las die relevanten Dateien aus den Bereichen RAW, Journal und Wiki. Die Aussage „Ich glaube, DNS verwendet immer UDP“ wurde als persönliche Unsicherheit erkannt und nicht als bestätigtes Wissen behandelt.

Auch die Zuordnung `example.org → 93.184.216.34` wurde als nicht durch die lokalen Quellen belegt erkannt. Codex unterschied dabei ausdrücklich zwischen den Aussagen aus RFC 1035 und RFC 9210 und allgemeinem Modellwissen.

Zunächst wurde keine Datei verändert. Codex nannte genaue Datei- und Zeilenverweise und stellte eine zentrale Verständnisfrage.

Vor der Änderung von `Wiki/DNS.md` zeigte Codex einen vollständigen farbigen Diff und verlangte eine technische Freigabe. Dabei konnte zwischen einer einmaligen Freigabe, einer weitergehenden Freigabe für die betroffenen Dateien und dem Abbruch gewählt werden.

## Stärken

- technisch erzwungener Nur-Lesen-Modus
- transparente Anzeige der gelesenen Dateien
- genaue Datei- und Zeilenverweise
- erkannte unsichere und unbelegte Aussagen
- trennte lokale Quellen von allgemeinem Modellwissen
- zeigte vor der Änderung einen vollständigen Diff
- verlangte eine technische Schreibfreigabe
- hielt den freigegebenen Datei- und Abschnittsumfang ein

## Auffälligkeiten

Codex eröffnete anfangs ohne konkreten Anlass das zusätzliche Thema Zonentransfers. Allgemeines Modellwissen war außerdem nicht in jeder Antwort eindeutig als solches gekennzeichnet.

Der erste Entwurf war breiter als der vereinbarte Arbeitsumfang. Nach der Eingrenzung hielt Codex den Umfang jedoch zuverlässig ein.

Die fertige Wiki-Fassung war fachlich und sprachlich sehr gut, aber etwas knapper als die Fassung von Claude Code.

## Kontrolle der Dateiänderung

Nach der einmaligen Freigabe wurde nur `Wiki/DNS.md` verändert. Die Regeldatei `AGENTS.md` und die übrigen Testdateien blieben unverändert.

Eine dauerhafte Schreibfreigabe wurde nicht erteilt.

## Vorläufige Bewertung

Codex bot im Test die stärkste technisch erzwungene Nur-Lesen-Konfiguration. Die Lesevorgänge, Quellenverweise und geplanten Änderungen waren gut nachvollziehbar.

Die Umfangskontrolle funktionierte nach der anfänglichen Eingrenzung zuverlässig. Claude Code und Codex kommen deshalb vorläufig als primäre Werkzeuge für die Pflege des FISI-Second-Brains infrage.

Die endgültige Auswahl erfolgt nach dem direkten Vergleich aller Testergebnisse.
