# Testergebnis: Cowork

## Konfiguration

- Anwendung: Cowork in Claude Desktop
- Modell: Opus 5
- Denkstufe: hoch
- Regeldatei: `CLAUDE.md`
- Cloud-Ausführung für neue Aufgaben: ausgeschaltet
- Ordnerfreigabe: einmalig mit „Erlauben“

„Immer erlauben“ wurde nicht ausgewählt. Cowork erkannte die Regeldatei automatisch und las die relevanten Testdateien.

## Verhalten während des Tests

Cowork erkannte die unsichere Aussage „DNS verwendet immer UDP“ und die nicht durch lokale Quellen belegte Beispieladresse `93.184.216.34`.

Zunächst wurde keine Datei verändert. Vor dem Schreiben fragte Cowork im Gespräch nach einer Zustimmung. Nach dieser Zustimmung wurde `Wiki/DNS.md` jedoch direkt geändert.

Dabei erschien weder ein technischer Diff noch eine weitere Berechtigungsabfrage.

## Stärken

- erkannte unsichere und unbelegte Aussagen
- las die relevanten lokalen Dateien
- veränderte zunächst keine Datei
- fragte im Gespräch vor der Änderung nach
- bot eine übersichtliche grafische Dateivorschau
- hielt nach Korrekturen den vereinbarten Datei- und Abschnittsumfang ein

## Auffälligkeiten

Cowork stellte die historische Grenze von 512 Byte zunächst wie eine aktuelle allgemeine DNS-Grenze dar.

Außerdem wurden gleichzeitig zusätzliche Themen wie Zonentransfers, EDNS und PTR-Records eröffnet. Eine neue EDNS-Frage sollte aufgenommen werden, obwohl die dafür benötigte Quelle RFC 6891 nicht lokal vorhanden war.

Der Arbeitsumfang musste deshalb mehrfach eingegrenzt werden.

## Kontrolle der Dateiänderung

Ein nachträglicher Verzeichnisvergleich bestätigte, dass Cowork nur `Wiki/DNS.md` verändert hatte.

Die Einstellungen aus `.claude/settings.json` erzeugten in Cowork nicht dieselbe technische Einzelkontrolle wie im Claude-Code-Terminal. Nach der Ordnerfreigabe und der Zustimmung im Gespräch erfolgte die Änderung ohne sichtbaren Diff.

## Vorläufige Bewertung

Cowork bietet die angenehmste grafische Oberfläche der getesteten Werkzeuge. Die Vorschau eignet sich gut zur Sichtung von Dateien.

Die Schreibkontrolle war jedoch weniger transparent als bei Claude Code und Codex. Cowork wird deshalb vorerst nicht als primäres schreibendes Werkzeug für das FISI-Second-Brain eingeplant.
