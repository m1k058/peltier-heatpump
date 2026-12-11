# KI im Team nutzen: Claude, ChatGPT, Gemini und andere

Alle im Team dürfen ihr eigenes Werkzeug nutzen. Damit keine Verwirrung entsteht, bekommt jedes Werkzeug dieselben Regeln aus **einer** Datei: `AGENTS.md`.

## Wie kommen die Regeln zum Werkzeug?

| Werkzeug | Was tun |
|---|---|
| Claude Code | Nichts. `CLAUDE.md` bindet `AGENTS.md` ein. |
| Codex, Cursor, GitHub Copilot (Agent-Modus) | Nichts. Sie lesen `AGENTS.md` automatisch. |
| Gemini CLI | Nichts. `.gemini/settings.json` zeigt auf `AGENTS.md`. |
| ChatGPT, Gemini oder Claude im Browser oder in der App | Haben keinen Zugriff aufs Repo. Siehe unten. |

## Chat im Browser oder in der App

1. Lege ein Projekt bzw. einen Gem bzw. ein eigenes GPT an (je nach Werkzeug) und lade diese drei Dateien als Wissen hoch: `AGENTS.md`, `docs/SCHNITTSTELLEN.md`, `docs/SICHERHEIT.md`.
2. Lade sie neu hoch, wenn sich eine der Dateien geändert hat. Die Chat-Werkzeuge sehen Änderungen im Repo nicht von selbst.
3. Beginne jede Aufgabe mit dem Einstiegs-Prompt aus `ki/PROMPTS.md` und nenne dein Arbeitspaket.
4. Ist der Chat sehr lang geworden, starte einen neuen mit dem Einstiegs-Prompt.

## Regeln für alle

- **Du bist verantwortlich** für das, was du committest. Lies KI-Ergebnisse, verstehe sie und teste sie.
- **Zahlen prüfen:** Die KI darf keine Datenblattwerte, Pins oder Grenzwerte liefern, die nicht aus einer Quelle stammen. Fordere die Quelle an.
- **Schnittstellen und Sicherheit** ändert die KI nicht eigenmächtig (siehe `AGENTS.md`). Gibt dir ein Chat Änderungen dafür, bring sie ins Team.
- **Keine Geheimnisse** in Chats einfügen (Passwörter, Zugangsdaten).
- **Kennzeichnung:** Wie KI-Nutzung im Bericht angegeben werden muss, klärt das Team mit der Betreuerin bzw. dem Betreuer (offener Punkt Nr. 12 in `docs/ENTSCHEIDUNGEN.md`).

## Wenn zwei KI-Antworten sich widersprechen

Die Datei im Repo gewinnt (`SCHNITTSTELLEN.md`, `SICHERHEIT.md`). Passt die Datei nicht mehr zur Realität, wird sie per Pull Request geändert, nicht umgangen.
