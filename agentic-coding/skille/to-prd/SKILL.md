---
name: to-prd
description: 'Zamienia ustalenia z rozmowy w PRD dużej inicjatywy: folder doc/plans/<slug>/ z prd.md (cel, decyzje, slice''y) i szkieletem backlog.md. Użyj, gdy właściciel prosi o PRD albo gdy praca jest za duża na zwykły plan gałęzi.'
argument-hint: "[opcjonalnie: tytuł inicjatywy]"
---

# `/to-prd`

Kolejność: `/grill` (opcjonalnie) → **`/to-prd`** → `/critical-prd-review` → `/to-tasks slice 1` → wykonanie.

Piszesz z tego, co już ustalono w rozmowie i co wynika z repo. Nie przesłuchujesz właściciela; od tego jest `/grill`. Pytasz tylko o decyzję produktową, bez której nie da się podzielić pracy.

Efekt: `doc/plans/<slug>/prd.md` i `doc/plans/<slug>/backlog.md`. Na zadania dzieli dopiero `/to-tasks`, slice po slice'ie, bo wcześniejszy podział dezaktualizuje się po pierwszym etapie.

## Kroki

1. **Kontekst.** Instrukcje projektu (`AGENTS.md` albo `CLAUDE.md`), `CONTEXT.md` (używaj jego słownictwa), związane ADR-y w `doc/decisions/`, inne inicjatywy w `doc/plans/` (czy się nie pokrywają) i kod, którego dotyczy praca.
2. **Podział na slice'y.** Każdy przechodzi przez wszystkie potrzebne warstwy i daje się pokazać lub sprawdzić samodzielnie. Zwykle 3–8. Mniej: może wystarczy zwykły plan `doc/plans/<gałąź>.md`. Więcej: rozważ dwa PRD. Pokaż podział właścicielowi prostym językiem. Gdy pracujesz bez niego, zatwierdź go sam i dopisz do listy decyzji na później.
3. **Slug.** Wybierasz sam: małe litery, myślniki, bez polskich znaków i numerów, krótki. Sprawdź, czy taki folder nie istnieje.
4. **`prd.md`**, potem **`backlog.md`** według wzorów. Warunki odbioru kopiujesz do backlogu, żeby wykonawca nie wracał do PRD przy każdym zadaniu.

Celuj w 150–300 linii PRD. Dłuższego właściciel nie przeczyta, a każdy kolejny agent płaci za jego objętość. Jedna reguła ma jedno miejsce: pełne kontrakty i tabele stanów idą do `Invariants`, a reszta do nich linkuje. Ścieżek plików w PRD nie podawaj, bo szybko się starzeją.

## Po napisaniu

- `/critical-prd-review` poprawia PRD w kolejnych wersjach. To normalne.
- Po werdykcie Ready przenieś ostateczne warunki odbioru do `backlog.md`, inaczej wykonawca dostanie stare.
- Po starcie implementacji zmiana wymagań to świadoma decyzja z właścicielem, a nie ciche poprawienie warunku pod gotowy kod.

## Wzór `prd.md`

Nagłówki slice'ów i pola `Slice purpose` oraz `Slice acceptance` czyta `/to-tasks`, więc zostaw je w tej formie.

```markdown
# <Tytuł inicjatywy>

## Problem
Z perspektywy użytkownika.

## Rozwiązanie
Z perspektywy użytkownika.

## User Stories
6–12 intencji, nie warunków odbioru.

1. Jako <aktor>, chcę <funkcja>, żeby <korzyść>

## Decyzje implementacyjne
Moduły, interfejsy, architektura, zmiany danych, kontrakty API. Po kilka zdań. Przy decyzji: co odrzucono.

## Decyzje testowe
Co będzie testowane i na jakim poziomie. Podobne testy, które już są w kodzie.

## Vertical slices

## Slice 1: <Krótki tytuł>

**Slice purpose:** <jedno lub dwa zdania: co działa po tym etapie>

**Slice acceptance:**
- <sprawdzalny warunek>
- <sprawdzalny warunek>

**Decyzje slice-level:** <opcjonalnie>

## Slice 2: <Krótki tytuł>

…

## Out of scope
Czego świadomie nie robimy.

## Invariants
Opcjonalnie: pełne kontrakty, tabele stanów, twarde limity.

## Dodatkowe uwagi
Opcjonalnie.
```

## Wzór `backlog.md`

```markdown
---
prd: prd.md
status: init
current_slice: null
total_slices: <N>
last_update: <RRRR-MM-DD>
---

# Backlog — <Tytuł inicjatywy>

> Backlog wykonawczy. Zakres i warunki odbioru pochodzą z [prd.md](prd.md).
> Statusy slice'ów: `[ ] niezdetailowany` | `🔄 in-progress` | `✅ done`.
> Statusy zadań: `[ ]` niezrobione | `🔄 in-progress` | `👀 to-review` | `✅ done`.

## Slice 1: <Tytuł z PRD> [ ] niezdetailowany

**Slice purpose** (z PRD): <kopia>
**Pełny kontekst:** [prd.md, slice 1](prd.md#slice-1-<slug-tytułu>)

**Slice acceptance** (z PRD):
- <kopia>

### Tasks

_Slice niezdetailowany. Uruchom `/to-tasks slice 1`._

---

## Slice 2: <Tytuł z PRD> [ ] niezdetailowany

…
```

Status frontmattera: `init` → `in-progress` → `done`. Status slice'a stoi w jego nagłówku.

$ARGUMENTS
