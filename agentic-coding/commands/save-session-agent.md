---
description: Zapisuje stan pracy agenta wykonawczego (kod, teksty, oferta, research) do doc/session/agent-session.md przed /clear albo przekazaniem pracy.
argument-hint: "[opcjonalna nazwa zapisu]"
---

Zapisz stan tej sesji tak, żeby nowa sesja mogła ją kontynuować po `/restore-session-agent`.

**Plik:** `doc/session/agent-session.md`, a z nazwą w argumencie `doc/session/agent-session-<nazwa>.md`. Folder utwórz w razie potrzeby i dopilnuj, żeby `doc/session/` było w `.gitignore`. Jeśli plik już istnieje, przenieś go do `doc/session/archive/<nazwa pliku>.$(date +%Y-%m-%d-%H%M)`. Nie nadpisuj: może to być niewczytany zapis innej sesji.

**Treść: 20–40 linii samej różnicy**, czyli to, czego nie ma jeszcze na dysku. Do planu, kroniki i PRD linkuj.

```markdown
# Agent session — <RRRR-MM-DD GG:MM>

## Rola i zadanie
<kim jesteś, gałąź i worktree, co robisz i na jakim etapie>

## Zrobione w tej sesji
- <commity, pliki, decyzje>

## Zostało
1. <…>

## Ustalenia z użytkownikiem
- <tylko niezapisane nigdzie indziej, także czego nie robić>

## Otwarte pytania i blokady
- <…>

## Kluczowe pliki
- <plan, kronika, źródła, ostatnio edytowane miejsce>

## Stan plików
<`git status --short` i ostatni commit; przy tekstach lista edytowanych plików>

## Następny krok po restore
<jedna konkretna czynność>
```

Bez haseł, kluczy i tokenów. Pliku nie commituj. Na koniec podaj ścieżkę i napisz, że można zrobić `/clear`, a potem `/restore-session-agent` (z nazwą, jeśli była).

$ARGUMENTS
