# Commands — slash commands dla session-state

Folder zawiera **slash commands** (nie skille) dla Claude Code. User wywołuje je świadomie przez `/<nazwa-komendy>`.

## Lokalizacja instalacji

`~/.claude/commands/<nazwa>.md` — tam Claude Code je wczytuje. Skopiuj pliki z tego folderu lub utwórz symlinki.

## Komendy w tym folderze

### Session-state

Manager i agent wykonawczy potrzebują save/restore kontekstu przy `/clear` (Memento problem). Komendy zapisują kontekst do plików tymczasowych w `doc/session/`, restore wczytuje + zdejmuje plik z aktywnej lokalizacji (folder ulotny — scratchpad między save a restore, gitignored, nie commituje się).

| Komenda | Opis | Plik docelowy |
|---|---|---|
| `/save-session-manager` | Zapisz strategy mode Code Managera | `doc/session/manager-session.md` |
| `/restore-session-manager` | Wczytaj + zarchiwizuj manager session | `doc/session/manager-session.md` |
| `/save-session-agent` | Universal save agenta wykonawczego (kod / copy / oferta / research) | `doc/session/agent-session.md` |
| `/restore-session-agent` | Wczytaj + zarchiwizuj agent session | `doc/session/agent-session.md` |

## Workflow

```
1. Pracujesz w sesji (manager albo agent wykonawczy)
2. Kontekst się zaśmieca / zbliżasz się do dumb zone: ~100k tokenów lub sygnały jakościowe (halucynacje nazw plików, rozmyte odpowiedzi).
3. Wywołujesz /save-session-<rola> — komenda zapisuje kontekst do doc/session/<rola>-session.md
4. /clear (Claude Code czyści kontekst)
5. /restore-session-<rola> — komenda wczytuje plik do nowej sesji + przenosi go do doc/session/archive/
6. Kontynuujesz pracę bez utraty kontekstu
```

## Universal `/save-session-agent`

Agent wykonawczy może pracować w różnych domenach (kod, copywriting, oferta, strategia, research). Zapis ma jeden wzór dla wszystkich: rola i zadanie, co zrobione, co zostało, niezapisane ustalenia, kluczowe pliki, następny krok. Przy tekstach zamiast stanu gita trafia do niego lista edytowanych plików.

## Mechanizm "archive after restore"

Folder `doc/session/` jest **ulotny** — aktywny zapis żyje tylko między save a restore. Po restore plik trafia do `doc/session/archive/`, żeby uniknąć confusion przy kolejnym save (no stale state); nie jest kasowany, bo nie ma go w gicie. Jeśli sanity check po restore wykrywa drift między plikiem a stanem repo — **plik zostaje na miejscu**, użytkownik decyduje, co obowiązuje. Gdy zapis istnieje już przy save, komenda przenosi go do archiwum zamiast nadpisać.

## Worktree per-branch

Każdy worktree ma własne `doc/session/` (osobna struktura plików per branch) — brak konfliktu między równoległymi sesjami managera/agentów.

## Gitignore

Folder `doc/session/` powinien być w `.gitignore` projektu, w którym używasz tych komend (NIE chcemy commit'ować ulotnych session-state'ów). Komendy save dopilnowują tego same.

## Why komendy, nie skille

- Komendy nie potrzebują auto-trigger — user świadomie wywołuje
- Krótki plik: `description`, `argument-hint` i sama procedura
- Świadoma decyzja: session-state to ręcznie wywoływany slash command, nie auto-triggered skill
