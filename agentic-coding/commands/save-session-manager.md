---
description: Zapisuje stan sesji Code Managera (gałęzie, agenci w tle, czekające decyzje) do doc/session/manager-session.md przed /clear albo przekazaniem pracy.
argument-hint: "[opcjonalna nazwa zapisu]"
---

Zapisz stan tej sesji tak, żeby nowa sesja managera mogła ją kontynuować po `/restore-session-manager`.

**Plik:** `doc/session/manager-session.md`, a z nazwą w argumencie `doc/session/manager-session-<nazwa>.md`. Folder utwórz w razie potrzeby i dopilnuj, żeby `doc/session/` było w `.gitignore`. Jeśli plik już istnieje, przenieś go do `doc/session/archive/<nazwa pliku>.$(date +%Y-%m-%d-%H%M)`. Nie nadpisuj: może to być niewczytany zapis innej sesji.

**Treść: 20–40 linii samej różnicy**, czyli to, czego nie ma jeszcze na dysku. Do planów, kronik i raportów linkuj.

```markdown
# Manager session — <RRRR-MM-DD GG:MM>

## Bieżąca inicjatywa
<co robimy i na jakim etapie>

## Gałęzie i worktree
<z `git worktree list`: gałąź, kto pracuje, etap>

## Agenci w tle
- `<agentId>`: <zadanie, worktree>. Przy restore najpierw sprawdź, czy żyje; pusty worktree nie znaczy, że agent nie działa.

## Co czeka
- [ ] <bramka u właściciela, decyzje po review, zgoda na duże wdrożenie: która gałąź>

## Ustalenia z właścicielem
- <tylko niezapisane nigdzie indziej: priorytety, zgody i ich zakres, czego nie robić>

## Kluczowe pliki
- <plan, PRD i backlog inicjatywy, kronika, raport review, ADR>

## Stan plików
<`git status --short` i ostatni commit>

## Następny krok po restore
<jedna konkretna czynność>
```

ID agenta jest konieczne: tylko po nim nowa sesja może sprawdzić, czy agent nadal pracuje.

Bez haseł, kluczy i tokenów. Pliku nie commituj. Na koniec podaj ścieżkę i napisz, że można zrobić `/clear`, a potem `/restore-session-manager` (z nazwą, jeśli była).

$ARGUMENTS
