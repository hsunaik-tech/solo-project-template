---
# paths: steuert, wann diese Regel in den Kontext geladen wird.
# Ohne paths: gilt die Regel immer (sparsam verwenden).
paths:
  - "src/api/**"
---

# Beispiel-Regel: API
<!-- Nur Regeln, die für diese Pfade relevant sind. Z. B.: -->
- Eingaben an API-Grenzen validieren.
- Fehler als strukturierte Antwort zurückgeben, keine nackten Stacktraces.
