---
description: Wczytuje stan pracy agenta wykonawczego z doc/session/agent-session.md, porównuje go z plikami i archiwizuje zapis.
argument-hint: "[opcjonalna nazwa zapisu]"
---

1. **Wczytaj** `doc/session/agent-session.md`, a z nazwą w argumencie `doc/session/agent-session-<nazwa>.md`. Gdy pliku nie ma, pokaż, co jest w `doc/session/` i `doc/session/archive/`, powiedz, w jakim folderze jesteś, i zatrzymaj się.
2. **Przeczytaj pliki z „Kluczowe pliki”.** Zapis jest tylko skrótem, a treść leży na dysku.
3. **Sprawdź stan w źródłach.** Kod: `git status --short`, `git branch --show-current`, `git log --oneline -5` względem „Stan plików”. Teksty i dokumenty: czy pliki istnieją i czy nie zmieniły się później. Gdy zapis i źródło się różnią, wygrywa źródło.
4. **Przy istotnej różnicy** (inna gałąź, praca już scalona, brak plików) napisz, co się nie zgadza, zapytaj, co obowiązuje, i zostaw zapis na miejscu.
5. **Gdy się zgadza**, zarchiwizuj. Nie kasuj, bo pliku nie ma w gicie:
   `mkdir -p doc/session/archive && mv doc/session/<plik> doc/session/archive/<plik>.$(date +%Y-%m-%d-%H%M)`
6. **Napisz krótko:** nad czym pracujesz, co zostało, co jest otwarte. Potem zacznij od „Następny krok po restore”.

$ARGUMENTS
