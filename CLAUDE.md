# countersign-legal (Website countersign.eu)

Inhalte werden aus dem Pact-Repo erzeugt (`npm run export:legal`), hier nicht von Hand ändern – außer `auth/` und `CNAME`.

## Vault (gilt automatisch, ohne Zuruf)
Sessions in diesem Ordner laden die LiveOS-Regeln aus `~/Code/Claude/CLAUDE.md` nicht mit. Deshalb hier:
Entscheidungen samt Begründung und Lernpunkte (Fehlerursachen, Stolperfallen) gehören in den
Obsidian-Vault `~/Obsidian/Robin/` – Pact-Notiz `01-Projekte/2026-08-09-pact-app-architektur-und-lernpunkte.md`, als datierter Nachtrag, plus eine Zeile in `_claude-index.md`.
Nicht erst auf Nachfrage, sondern sobald eine Entscheidung fällt oder ein Fehler verstanden ist;
spätestens vor dem letzten Bericht. Kriterien in `~/Obsidian/Robin/CLAUDE.md`. Danach im Vault
committen und pushen. Code-Details bleiben im Repo.
