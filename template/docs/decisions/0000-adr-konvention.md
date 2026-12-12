# ADR-Konvention

Dateiname: `NNNN-kurzer-titel.md`, fortlaufend, keine Lücken füllen.
Akzeptierte ADRs nie ändern. Kurswechsel = neuer ADR, der den alten ersetzt (Status: „Ersetzt durch NNNN").

# 0000. ADRs verwenden

- Status: akzeptiert
- Datum: 2026-12-12

## Kontext
Architektur-Entscheidungen sollen nachvollziehbar bleiben, auch für KI-Agenten in späteren Sessions.

## Entscheidung
Entscheidungen werden als ADRs in `docs/decisions/` abgelegt. `AGENTS.md` verweist darauf, statt Begründungen zu duplizieren.

## Konsequenzen
- Vor Architektur-Änderungen diesen Ordner lesen.
- ADR = warum; `AGENTS.md` = wie wir arbeiten.
