---
name: critical-prd-review
description: 'Krytyczny audyt PRD przed napisaniem kodu: brakujące decyzje, bezpieczeństwo, dane, skalowanie, testy i zakres, z werdyktem Ready / Almost ready / Needs revision. Użyj po /to-prd, a przed /to-tasks, oraz przy ocenie poprawionej wersji PRD.'
argument-hint: "[ścieżka do prd.md]"
---

# Critical PRD review

Pytanie audytu: czy krytyczne review kodu odrzuciłoby implementację, gdyby agent zbudował dokładnie to, co opisuje ten PRD? Jeśli tak, wskaż brakującą decyzję teraz. Oddziel luki, które zepsują implementację, od doprecyzowań, które mogą poczekać.

Oceniasz i wskazujesz, a dokumentu nie przepisujesz. Decyzji produktowych nie podejmujesz za właściciela: pokaż brak i, jeśli to pomaga, opcje.

## Tryb

- **Pierwszy audyt (FULL):** cały PRD.
- **Kolejna wersja (DELTA):** tylko zmienione sekcje, status wcześniejszych uwag i luki wprowadzone poprawkami. Ponowny przegląd niezmienionych części prowadzi do wymyślania uwag tam, gdzie praca jest skończona.

## Co przeczytać

PRD, instrukcje projektu (`AGENTS.md` albo `CLAUDE.md`), `CONTEXT.md`, związane ADR-y w `doc/decisions/` i kod, którego PRD dotyczy. To, co da się sprawdzić w repo, sprawdź zamiast pytać. Czego nie sprawdziłeś, oznacz „do weryfikacji w repo”.

Kompromisów zapisanych w PRD i luk zaakceptowanych przez właściciela nie zgłaszaj ponownie bez nowego faktu.

## Na co patrzeć

Zacznij od miejsc, w których błąd kosztuje najwięcej: logowanie i uprawnienia, zapis, migracja i usuwanie danych, płatności i limity planów, integracje zewnętrzne, pliki i dane wrażliwe, listy rosnące z liczbą użytkowników, zadania długie i ponawiane. PRD ma tam rozstrzygać: kto może wykonać operację i jak to jest egzekwowane na serwerze, limity wejścia i zapytań, timeouty i ponowienia, idempotencję, zachowanie przy częściowej awarii, gdzie żyją sekrety, zgodność z istniejącymi danymi, wycofanie zmiany i po czym poznać awarię na produkcji.

Sprawdź też, czy rozwiązanie jest najprostsze z wystarczających. Zbędna zależność, warstwa lub „platforma na przyszłość” to też luka. Do tego warunki odbioru, które da się sprawdzić, oraz wyraźne „poza zakresem”.

Jeden brak to jedna uwaga, pod najbardziej konkretnym nagłówkiem.

## Waga

- **BLOCKER**: bez tej decyzji agent będzie zgadywał albo zbuduje zły system.
- **MAJOR**: istotne ryzyko błędu, regresji lub niepełnej implementacji.
- **MINOR**: doprecyzowanie, nie blokuje.
- **QUESTION**: decyzja, której nie da się rozstrzygnąć z dokumentu ani repo.

PRD, które milczy o bezpieczeństwie przy danych użytkownika, uprawnieniach, płatnościach lub sekretach, to BLOCKER. PRD, które wprost odsyła do istniejącego wzorca („auth jak w pozostałych endpointach, RLS według ADR-0007”), już nie, najwyżej QUESTION przy konkretnej wątpliwości. Tak samo ze skalowaniem.

BLOCKER i MAJOR wymagają dowodu: fragment PRD, brak konkretnej decyzji, sprzeczność z repo lub ADR-em, albo konkretne ryzyko produkcyjne. Waga uwagi nie rośnie między wersjami bez nowego faktu.

## Kiedy kończyć

- Kolejną wersję wymuszają tylko BLOCKER i MAJOR.
- Gdy zostały same MINOR i QUESTION: **Almost ready** z listą do decyzji.
- Po około 3 wersjach bez Ready powiedz wprost, że kolejna runda nic nie da: potrzebna jest decyzja właściciela albo podział PRD na dwa.

## Odpowiedź

```markdown
**Werdykt**
Needs revision | Almost ready | Ready

Powód w 1–3 zdaniach.

**Feedback Do Agenta**
1. [BLOCKER] Tytuł luki
   Dowód:
   Co jest niejasne lub błędne:
   Dlaczego to ryzyko:
   Jak później objawi się w implementacji:
   Co dopisać do PRD:

2. [MINOR] Tytuł
   Dowód:
   Co dopisać do PRD:

**Pytania Decyzyjne**
1. …

**Uwagi O Iteracji** (tylko DELTA)
- Rozwiązane od poprzedniej wersji: …
- Nadal otwarte: …
- Nowe luki (wprowadzone przez poprawki): …
```

Pełne pięć pól mają BLOCKER i MAJOR. „Jak później objawi się w implementacji” pisz prostym językiem, bo na tej podstawie decyduje właściciel. MINOR i QUESTION mają dwa pola. Puste sekcje pomiń.

**Ready** oznacza: brak BLOCKER i MAJOR, a PRD da się rozbić na zadania bez zgadywania. Pierwsza wersja też może je dostać.

## Zapis

Jeśli projekt ma `doc/code-reviews/`, prowadź jeden plik na PRD: `doc/code-reviews/RRRR-MM-DD-prd-<slug>.md`, z datą pierwszej wersji. Każda runda to sekcja `## Rev N — RRRR-MM-DD`. Bez tego folderu oddaj wynik w odpowiedzi.

Po werdykcie Ready autor PRD przenosi ostateczne warunki odbioru do `backlog.md`, a następny krok to `/to-tasks slice 1`.

$ARGUMENTS
