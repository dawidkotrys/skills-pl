---
name: to-tasks
description: 'Rozpisuje jeden slice z doc/plans/<slug>/backlog.md na 3–7 zadań wykonawczych z plikami i warunkami odbioru. Użyj po PRD z werdyktem Ready albo po zakończeniu poprzedniego slice''a, wywołując `/to-tasks slice <N>`.'
argument-hint: "[slice <N>]"
---

# `/to-tasks`

Kolejność: `/to-prd` → `/critical-prd-review` → **`/to-tasks slice N`** → wykonanie → domknięcie → `/to-tasks slice N+1`.

Rozpisujesz tylko jeden slice. Następne rozpisuje się po zakończeniu poprzedniego, bo jego wynik zwykle zmienia plan.

## Kroki

1. **Wybierz slice.** Z argumentu, a bez niego pierwszy z `[ ] niezdetailowany`. Jeśli aktywnych jest kilka inicjatyw i nie wiadomo, o którą chodzi, zapytaj. Jeśli wszystkie slice'y są rozpisane, powiedz to i zakończ.
2. **Przeczytaj** `prd.md` (problem, decyzje, `Invariants`, ten slice), `backlog.md`, `CONTEXT.md`, związane ADR-y i kod, którego dotkną zadania. Sprawdź, czy pliki, które wpiszesz, istnieją; nowe oznacz jako nowe.
3. **Rozpisz zadania** i wstaw je do `backlog.md`.
4. **Odpowiedz krótko:** co rozpisane i co trzeba dopisać do planu gałęzi (wspólny kod z innym slice'em, ADR do przeczytania, niedokończona zależność). Bez pustych punktów.

Jeśli slice nie ma warunków odbioru albo jest niejasny, nie zgaduj. Wskaż, czego brakuje w PRD.

## Zadania

Jedno zadanie to jedna logiczna całość ze sprawdzalnym warunkiem odbioru, a nie jeden plik. Zwykle 3–7 na slice. Więcej oznacza, że slice warto podzielić.

```markdown
- [ ] **T<slice>.<nr>** <Tytuł w trybie rozkazującym> — `ścieżka/głównego-pliku.ts`
  - Acceptance: <co da się zaobserwować, gdy zadanie jest gotowe>
  - Test: <opcjonalnie: scenariusz albo plik testu>
```

- Acceptance to obserwowalny wynik: „callback w mniej niż 2 s od pojawienia się pliku”, a nie „zaimplementuj watcher”.
- Gdy zadanie realizuje kontrakt opisany w PRD, linkuj do `prd.md#invariants` i podaj 2–3 widoczne skutki. Przepisany kontrakt rozjedzie się przy pierwszej zmianie PRD.
- Nieoczywistą zależność dopisz w Acceptance. Bez szacunków, poziomów ryzyka i opisów „co jeśli”; na przebieg pracy jest kronika.

Przykład:

```markdown
- [ ] **T2.1** Dodaj obserwowanie folderu — `src/hooks/useFileWatcher.ts`
  - Acceptance: `onNewFile(path)` odpala się raz, w mniej niż 2 s od pojawienia się pliku
  - Test: szybkie usunięcie i ponowne dodanie pliku nie daje dwóch zdarzeń

- [ ] **T2.2** Wysyłka bez duplikatów — `src/services/uploader.ts`
  - Acceptance: druga wysyłka tego samego pliku zwraca zapisany wynik bez zapytania do sieci
```

## Zmiany w `backlog.md`

Edytuj tylko ten slice i frontmatter:

1. `current_slice: <N>`, `last_update: <RRRR-MM-DD>`, a `status: init` zmień na `in-progress`.
2. W nagłówku slice'a zamień `[ ] niezdetailowany` na `🔄 in-progress`:
   `## Slice <N>: <tytuł> 🔄 in-progress`
3. W `### Tasks` wstaw zadania zamiast tekstu zastępczego.

## Kto zmienia statusy później

| Status zadania | Kiedy | Kto |
|---|---|---|
| `[ ]` | po rozpisaniu | ten skill |
| `🔄 in-progress` | start pracy | wykonawca |
| `👀 to-review` | implementacja gotowa | wykonawca |
| `✅ done` | po review lub odbiorze | manager (Tryb 5 w `/code-manager`) |

Gdy review cofa zadanie, manager zmienia `👀` na `🔄` i dopisuje link do uwagi. Nagłówek slice'a dostaje `✅ done` po scaleniu (Tryb 5C).

$ARGUMENTS
