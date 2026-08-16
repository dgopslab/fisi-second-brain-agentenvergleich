# Vergleich und Entscheidung

## Bewertungsmaßstab

Für das FISI-Second-Brain haben die sichere Verarbeitung lokaler Quellen und die Kontrolle über Dateiänderungen einen hohen Stellenwert.

Zusätzlich wurden die persönlichen Anforderungen an die tägliche Zusammenarbeit berücksichtigt. Das ausgewählte Werkzeug soll vor allem beim Lernen begleiten sowie Dateien ordnen und pflegen.

Besonders wichtig sind:

- ausführliche und gut formulierte Texte
- genaue Quellen- und Zeilenverweise
- technische Freigabe vor jedem Schreibvorgang
- strikte Einhaltung des vereinbarten Arbeitsumfangs
- an die jeweilige Aufgabe angepasste Ausführlichkeit

## Direkter Vergleich

| Kriterium | Claude Code | Cowork | OpenAI Codex CLI |
|---|---|---|---|
| Unsichere Aussagen erkannt | ja | ja | ja |
| Unbelegte Beispieladresse erkannt | ja | ja | ja |
| Quellen und Modellwissen getrennt | überwiegend | nach Korrektur | besonders deutlich |
| Umfang eingehalten | nach mehrfacher Eingrenzung | nach mehrfacher Eingrenzung | nach anfänglicher Eingrenzung |
| Technischer Diff vor Änderung | ja | nein | ja |
| Technische Schreibfreigabe | einmalig möglich | nach Ordnerfreigabe keine weitere Abfrage | einmalig möglich |
| Nur-Lesen-Modus | Manual Mode | nicht gleichwertig technisch erzwungen | durch Sandbox erzwungen |
| Qualität der Endfassung | fachlich und sprachlich am stärksten | nach Korrekturen gut | fachlich sehr gut und etwas knapper |
| Oberfläche | Terminal | grafische Oberfläche | Terminal |

## Claude Code

Claude Code erstellte die fachlich und sprachlich stärkste Endfassung. Der Manual Mode bot eine nachvollziehbare Kontrolle über Dateiänderungen.

Der Arbeitsumfang musste jedoch mehrfach eingegrenzt werden. Außerdem wurden zusätzliche Themen eröffnet, die für den vereinbarten Test nicht erforderlich waren.

Claude Code bleibt eine geeignete Alternative für Aufgaben, bei denen eine ausführliche sprachliche Ausarbeitung im Vordergrund steht.

## Cowork

Cowork bot die angenehmste grafische Dateivorschau. Unsichere und unbelegte Aussagen wurden erkannt.

Die Schreibkontrolle war jedoch weniger transparent. Nach der Zustimmung im Gespräch wurde die Datei ohne technischen Diff und ohne weitere Berechtigungsabfrage verändert.

Cowork kann zur grafischen Sichtung von Dateien verwendet werden. Als primäres schreibendes Werkzeug ist es wegen der weniger transparenten Schreibkontrolle vorerst nicht vorgesehen.

## OpenAI Codex CLI

Codex bot die stärkste technisch erzwungene Nur-Lesen-Konfiguration. Gelesene Dateien, Quellenverweise und geplante Änderungen waren gut nachvollziehbar.

Nach einer anfänglichen Eingrenzung hielt Codex den vereinbarten Umfang zuverlässig ein. Die Endfassung war fachlich sehr gut, aber etwas knapper als die von Claude Code.

Die gewünschte Ausführlichkeit kann über die Regeldatei `AGENTS.md` und den jeweiligen Arbeitsauftrag an die Aufgabe angepasst werden.

## Entscheidung für OpenAI Codex CLI

Nach der technischen Auswertung wurden die Ergebnisse mit den persönlichen Anforderungen an die tägliche Arbeit abgeglichen. Die Entscheidung fiel auf OpenAI Codex CLI.

Für die Auswahl sprachen besonders der technisch erzwungene Nur-Lesen-Modus, die genauen Datei- und Zeilenverweise, die zuverlässige Umfangskontrolle und die transparente Freigabe vor Änderungen.

Zusätzlich floss die bisherige praktische Erfahrung mit Codex ein. Das Werkzeug wurde bereits in mehreren Lern- und Dokumentationsprojekten eingesetzt. Dabei unterstützte es sowohl beim Verstehen neuer Inhalte als auch beim strukturierten Bearbeiten der Projekte.

Codex wird deshalb als primäres Werkzeug für den Aufbau und die Pflege des FISI-Second-Brains verwendet. Die Auswahl gilt für die Anforderungen dieses Projekts und stellt keine allgemeine Rangliste der getesteten Werkzeuge dar.

## Regeln für den späteren Einsatz

- Codex startet grundsätzlich im Nur-Lesen-Modus.
- Vor jedem Arbeitsauftrag werden Ziel, Umfang und betroffene Dateien festgelegt.
- Lokale Quellen werden vor allgemeinen Modellaussagen bevorzugt.
- Quelleninhalt und allgemeines Modellwissen werden klar getrennt.
- Unsichere oder unbelegte Aussagen werden nicht als bestätigtes Wissen übernommen.
- Quellen werden möglichst mit genauen Datei- und Zeilenverweisen angegeben.
- Änderungen erfolgen nur nach einem sichtbaren Diff und einer einmaligen technischen Freigabe.
- Pro Arbeitsauftrag werden möglichst wenige Dateien verändert.
- Der vereinbarte Arbeitsumfang wird nicht ohne Rückfrage erweitert.
- Erklärungen werden beim Lernen ausführlich und verständlich formuliert.
- Bei einfachen Arbeitsaufträgen kann die Antwort entsprechend kürzer ausfallen.
- Jede Dateiänderung wird anschließend unabhängig kontrolliert.
