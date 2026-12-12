# {{project_name}}

{{project_description}}

Diese Datei ist die einzige Wahrheitsquelle für projektweite Regeln.
- `CLAUDE.md` importiert sie per `@AGENTS.md` (nichts doppelt pflegen).
- Budget: unter 200 Zeilen. Details nach `docs/` verlinken statt einbetten.
- Neue Regel nur aufnehmen, wenn dasselbe Problem ein zweites Mal auftritt.

## Stack
<!-- Sprache, Framework, Paketmanager, Laufzeitversion. -->

## Kommandos
| Aufgabe | Befehl |
| ------- | ------ |
| Installieren | <!-- --> |
| Dev-Server | <!-- --> |
| Tests | <!-- --> |
| Linter | <!-- --> |
| Formatierung | <!-- --> |
| Build | <!-- --> |

## Konventionen
<!-- Nur projektweite, nicht aus dem Code ableitbare Regeln. -->
- Vor Architektur-Änderungen `docs/decisions/` lesen; akzeptierte ADRs nicht brechen.
- Was ein Linter/Formatter erzwingen kann, gehört dorthin, nicht in diese Datei.

## Verzeichnisse
| Ort | Zweck |
| --- | ----- |
| `AGENTS.md` | Diese Datei: wie wir arbeiten |
| `.claude/rules/` | Pfad-spezifische Regeln (laden nur bei passenden Dateien) |
| `.claude/skills/` | Wiederholbare Abläufe (laden erst bei Aufruf) |
| `.claude/agents/` | Rollen auf Abruf, z. B. read-only Reviewer |
| `docs/decisions/` | ADRs: warum etwas so entschieden wurde |
| `docs/specs/` | Spezifikation vor der Implementierung |
| `knowledge/` | Domänenwissen, on-demand |
| `scripts/` | Ausführbare Hilfsskripte |

## Bekannte Fallstricke
<!-- Nur verifizierte Probleme mit Konsequenz. -->
- Markdown-Regeln sind weicher Kontext, keine Garantie. Was nie passieren darf, gehört in `.claude/settings.json` (Permissions/Hooks) oder CI.
