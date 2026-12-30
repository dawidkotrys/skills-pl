---
description: Wczytuje stan sesji Code Managera z doc/session/manager-session.md, porównuje go z repo, sprawdza agentów w tle i archiwizuje zapis.
argument-hint: "[opcjonalna nazwa zapisu]"
---

1. **Wczytaj** `doc/session/manager-session.md`, a z nazwą w argumencie `doc/session/manager-session-<nazwa>.md`. Gdy pliku nie ma, pokaż, co jest w `doc/session/` i `doc/session/archive/`, powiedz, w jakim worktree jesteś, i zatrzymaj się.
2. **Przeczytaj pliki z „Kluczowe pliki”.** Zapis jest tylko skrótem, a treść leży na dysku.
3. **Porównaj z repo:** `git status --short`, `git branch --show-current`, `git worktree list`, `git log --oneline -5`. Sprawdź też, czy czekające sprawy nie zostały już załatwione (scalona gałąź, gotowy raport). Gdy zapis i repo się różnią, wygrywa repo.
4. **Sprawdź agentów w tle**, jeśli zapis ich wymienia (niżej). Zrób to przed każdą decyzją za nich.
5. **Przy istotnej różnicy** napisz, co się nie zgadza, zapytaj, co obowiązuje, i zostaw zapis na miejscu.
6. **Gdy się zgadza**, zarchiwizuj. Nie kasuj, bo pliku nie ma w gicie:
   `mkdir -p doc/session/archive && mv doc/session/<plik> doc/session/archive/<plik>.$(date +%Y-%m-%d-%H%M)`
7. **Napisz krótko:** gdzie jesteśmy, co czeka na właściciela, od czego zaczynasz. Potem zacznij.

## Czy agent w tle żyje

Zastępcę uruchamiasz dopiero, gdy wiesz na pewno, że poprzedni agent nie działa. Zdarzyło się, że uznany za martwego agent pracował dalej i powstały dwie wersje tej samej pracy.

- Pusty worktree, brak gałęzi i brak kroniki niczego nie dowodzą. Agent może długo czytać, zanim cokolwiek zapisze.
- TaskList to lista zadań do śledzenia, nie lista żywych agentów. Pusty wynik też niczego nie dowodzi.
- Świeże pliki wyjściowe w Claude Code, z ID agenta w nazwie:
  `ls -lat /private/tmp/claude-$(id -u)/<project-slug>/*/tasks/*.output 2>/dev/null | head`
- Wyślij wiadomość na zapisane ID (SendMessage). Jeśli to nic nie da, zapytaj właściciela, czy widzi agenta w `/tasks`.

$ARGUMENTS
