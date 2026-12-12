# solo-project-template

Projekt-Vorlage nach dem Prinzip „Folder Structure statt Agents":
Ein Agent + sauberes Dateisystem statt vieler spezialisierter Agenten.
Wissen, Regeln, Rollen und Entscheidungen liegen als Markdown im Repo — versionierbar, lesbar, tool-unabhängig.

Funktioniert mit Claude Code, Hermes Agent, Codex und Cursor.

## Aufbau

```
template/                 <- wird in neue Projekte kopiert
├── AGENTS.md             <- einzige Wahrheitsquelle (Zweck, Kommandos, Konventionen)
├── CLAUDE.md             <- nur "@AGENTS.md" (Import-Shim, nichts doppelt pflegen)
├── CLAUDE.local.md       <- persönliche Overrides, per .gitignore ausgeschlossen
├── .env.example          <- Platzhalter ohne echte Werte
├── .claude/
│   ├── settings.json     <- harte Leitplanken (Permissions, z. B. .env lesen verboten)
│   ├── rules/            <- pfad-spezifische Regeln (paths:-Frontmatter)
│   ├── skills/<name>/    <- wiederholbare Abläufe, laden erst bei Aufruf
│   └── agents/           <- Rollen auf Abruf, z. B. read-only Reviewer
├── docs/
│   ├── decisions/        <- ADRs (warum entschieden) + Vorlage
│   └── specs/            <- Spezifikation vor Implementierung + Vorlage
├── knowledge/            <- Domänenwissen, on-demand
├── src/  tests/  scripts/
```

## Verwendung

### Variante A: Copier (empfohlen — einzige Variante mit Update-Pfad)

```bash
# einmalig installieren
uv tool install copier

# neues Projekt
copier copy gh:hsunaik-tech/solo-project-template ./mein-projekt

# später, wenn sich das Template verbessert hat:
cd mein-projekt
copier update        # 3-Wege-Merge, eigene Änderungen bleiben erhalten
```

`AGENTS.md` und `.env.example` sind in `_skip_if_exists` eingetragen und werden
bei Updates nicht überschrieben.

### Variante B: GitHub-Template (ohne Installation)

Auf der Repo-Seite: „Use this template" → „Create a new repository".
Der neue Repo enthält dann `template/` als Unterordner — dessen Inhalt eine
Ebene nach oben verschieben und `template/` löschen. Kein Update-Pfad.

## Grundregeln (Kurzfassung)

- Ein Fakt, ein Ort. `AGENTS.md` = wie wir arbeiten; `docs/decisions/` = warum.
- `AGENTS.md` unter ~200 Zeilen halten, Details verlinken statt einbetten.
- Neue Regel nur, wenn dasselbe Problem ein zweites Mal auftritt.
- Markdown ist weicher Kontext. Was garantiert nie passieren darf, gehört in
  Permissions/Hooks (`.claude/settings.json`) oder CI — nicht in Prosa.
- Keine Windows-Symlinks für `CLAUDE.md` → `@AGENTS.md`-Import verwenden.
- Alle 3 Monate Regeln prunen (tote Pfade, Widersprüche).

## Wann doch echte Subagents

Erst wenn: (1) große Logs/Exploration den Hauptkontext fluten, (2) unabhängige
Pakete wirklich parallel laufen sollen, (3) andere Tool-Rechte nötig sind
(z. B. read-only Audit), (4) etwas deterministisch erzwungen werden muss.

## Quellen

- https://agents.md/
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/skills
- https://www.anthropic.com/research/building-effective-agents
- https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- https://adr.github.io/madr/
- https://copier.readthedocs.io
- https://hermes-agent.nousresearch.com/docs/user-guide/configuration
