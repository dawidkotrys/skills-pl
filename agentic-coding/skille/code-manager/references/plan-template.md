# Plan i zlecenie dla wykonawcy

Wykonawca startuje z czystym kontekstem. Plan daje mu cel, granice i warunki odbioru, a rozwiązanie wybiera sam. Długość zależy od zadania: poprawka literówki to kilka linii. Nie przepisuj zasad z instrukcji projektu ani treści PRD, tylko linkuj.

## Plan: `doc/plans/<gałąź>.md` (Tryb 4A)

```markdown
# <Tytuł zrozumiały dla właściciela>

**Branch:** `<gałąź>` · **Źródło:** `<gałąź źródłowa>` · **Data:** RRRR-MM-DD
**Status:** draft | in progress | ready for merge | merged

## Cel
Co robimy i dlaczego teraz. Co zobaczy użytkownik.

## Zakres i warunki odbioru
- [ ] <sprawdzalny warunek>

Poza zakresem: <co świadomie zostawiamy>

## Od czego zacząć
Pliki do przeczytania i powód. Wcześniejsze decyzje: linki do kronik i ADR-ów.

## Praca równoległa
Kto pracuje obok, w jakim worktree, czego nie dotykać, kto scala pierwszy.

## Pułapki
Tylko to, czego nie widać w kodzie.

## Scenariusze testowe
Główna ścieżka i te przypadki brzegowe, które naprawdę mogą się zdarzyć.

## Koniec pracy
<skrót z lifecycle-3stop.md>
```

Puste sekcje pomiń.

## Plan bridge: `doc/plans/<slug>/bridges/<gałąź>.md` (Tryb 4B)

Te same nagłówki, ale tylko z treścią, której nie ma w `../prd.md` i `../backlog.md`. Na górze linki do obu i do sekcji slice'a, jedno zdanie o jego miejscu w całości oraz to, co należy do innych slice'ów. Zwykle wystarcza 30–50 linii.

## Zlecenie: prompt startowy subagenta

- jedno zdanie o celu i link do planu, który ma przeczytać najpierw,
- ścieżka worktree, gałąź i gałąź źródłowa,
- czego nie ruszać, bo pracuje nad tym ktoś inny,
- skille do użycia (`/kronikarz live`, przy bugu `/diagnose`),
- jak kończy i co raportuje: skrót z planu.

Przy ryzykownej zmianie poproś o plan rozwiązania przed kodowaniem. Przy zwykłej to tylko opóźnia pracę.

## `doc/plans/README.md`, gdy folder powstaje pierwszy raz

```markdown
# Plany pracy

- `<gałąź>.md`: plan samodzielnego zadania.
- `<slug>/`: duża inicjatywa, czyli `prd.md`, `backlog.md` i plany gałęzi w `bridges/`.
- `archive/`: zakończone inicjatywy.

Plan powstaje przed pracą i zostaje po scaleniu. Co naprawdę zrobiono i dlaczego, jest w `doc/history/`.
```
