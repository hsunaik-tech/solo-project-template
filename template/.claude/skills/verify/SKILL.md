---
name: verify
description: Use when finishing a code change. Runs tests, linter and build and reports real output.
---

# Verify

Vor dem Fertigmelden einer Änderung:

1. Test-Kommando aus `AGENTS.md` ausführen, Ausgabe prüfen.
2. Linter und Formatierung ausführen.
3. Build ausführen, wenn vorhanden.
4. Ergebnis ehrlich melden: was grün ist, was fehlschlägt, was nicht ausgeführt wurde.

Niemals „Tests bestanden" behaupten, ohne sie ausgeführt zu haben.
