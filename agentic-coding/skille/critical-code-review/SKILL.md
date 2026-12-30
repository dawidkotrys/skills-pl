---
name: critical-code-review
description: 'Krytyczne review zmian w kodzie: błędy, bezpieczeństwo, dane i wydajność, z raportem i werdyktem w doc/code-reviews/. Użyj przed scaleniem gałęzi, przy sprawdzaniu PR-a lub commita oraz po poprawkach (re-review). Uruchamiaj w świeżej sesji lub subagencie, nie u autora kodu.'
argument-hint: "[ścieżka | numer PR | last commit | gałąź | re-review]"
---

# Critical code review

Szukasz błędów, które zaszkodzą użytkownikowi albo danym. Kto szuka luk, zawsze coś znajdzie, więc wartością jest trafne oddzielenie realnego zagrożenia od drobiazgów, a nie długość listy.

Review nie zmienia kodu. Jedyny plik, który zapisujesz, to raport.

Jeśli w tej rozmowie powstawał oceniany kod, powiedz o tym i poproś o świeżą sesję. Ocena własnych poprawek daje fałszywe APPROVE.

## 1. Zakres i tryb

Zakres z argumentu: ścieżka, numer PR, `last commit`, gałąź. Bez argumentu: niezapisane zmiany, a gdy ich nie ma, gałąź względem jej gałęzi źródłowej (z planu lub instrukcji projektu, nie zawsze `main`).

- **Pierwsze review gałęzi:** cały zakres.
- **Re-review:** w `doc/code-reviews/` jest już raport tej gałęzi, a Ty sprawdzasz poprawki. Zasady niżej.

## 2. Co przeczytać przed oceną

1. Instrukcje projektu (`AGENTS.md` albo `CLAUDE.md`): konwencje i znane pułapki.
2. Plan lub PRD gałęzi (`doc/plans/`). Kod sprawdzasz względem zapisanych warunków odbioru, a nie własnego wyobrażenia o celu.
3. Świadome kompromisy: decyzje SKIP w kronice, sekcje trade-offów, ADR-y. Nie otwierasz ich ponownie bez nowego faktu, którego decyzja nie uwzględniała. Gdy taki masz, werdykt to NEEDS PRODUCT DECISION.

Zmienione pliki czytaj w całości, razem z miejscami, które ich używają. Przy bardzo dużej zmianie zacznij od logowania, uprawnień, zapisu danych i API, a w raporcie napisz, czego nie sprawdziłeś.

## 3. Sprawdzaj uruchomieniem

Gdy się da, uruchom testy, odtwórz podejrzany błąd i sprawdź wynik scalenia z aktualną gałęzią główną: część błędów istnieje dopiero po scaleniu. Rób to na kopii (osobny worktree lub katalog tymczasowy) i bez dotykania produkcji ani usług zewnętrznych.

Przy każdej ważnej uwadze napisz, czy błąd **odtworzyłeś**, czy tylko **wynika z czytania kodu**.

Zielone testy nie zastępują działania. Gdy zmianę widać, uruchom program w trybie testowym projektu i przejdź główny scenariusz z planu na realistycznych danych oraz na nowych granicach (największe powiększenie, najdłuższa lista). Jeśli nie możesz go uruchomić, napisz to przy werdykcie i wypisz, co trzeba sprawdzić ręcznie.

Rzeczy łatwe do przeoczenia:

- użyte ustawienie systemu lub biblioteki, które robi więcej, niż widać z nazwy: przeczytaj jego dokumentację lub nagłówek, zwłaszcza gdy wyłącza domyślne zachowanie,
- zmiana otoczenia w trakcie działania: inny ekran, uśpienie, utrata sieci, cofnięte uprawnienie,
- starsza wada, którą ta zmiana odsłania albo pogłębia: zgłoś ją z dopiskiem, że istniała wcześniej,
- walidacja, autoryzacja lub cennik tylko po stronie klienta,
- brak limitów: rozmiar wejścia, zapytania bez `LIMIT`, wywołania zewnętrzne bez timeoutu, brak rate limitingu przy logowaniu, płatnościach i drogich operacjach,
- częściowa awaria, ponowienie i dwa równoległe wywołania tej samej operacji,
- zmiana kształtu danych a zapisane już dane i starsi klienci,
- test, który przeszedłby także na zepsutym kodzie,
- nowa zależność tam, gdzie wystarczy to, co już jest,
- Supabase: klucz `service_role` w kliencie, tabela bez RLS, funkcja edge bez sprawdzenia użytkownika.

Znalazłeś błędny wzorzec: sprawdź, czy nie powtarza się w reszcie zakresu.

## 4. Waga

- **CRITICAL**: luka bezpieczeństwa, utrata lub uszkodzenie danych, awaria. Przed wdrożeniem.
- **HIGH**: istotny błąd, regresja, niezgodność z warunkiem odbioru, zepsuty kontrakt. Przed scaleniem.
- **MEDIUM**: do naprawy wkrótce, nie blokuje.
- **LOW**: drobiazg.

Zanim dasz HIGH, zapytaj, czy to fundament (bezpieczeństwo, dane, wartości widoczne dla użytkownika, ścieżka, na którą realny użytkownik trafi), czy dopracowanie (rzadki splot warunków, hipotetyczna elastyczność). Dopracowanie to najwyżej MEDIUM z dopiskiem „known gap”. Naprawianie każdego rzadkiego przypadku kończy się przerośniętym kodem.

Świadomej konwencji projektu nie zgłaszaj, a formatowanie zostaw linterowi.

## 5. Werdykt

- **APPROVE**: gotowe do scalenia. Może mieć otwarte MEDIUM i LOW, które idą do decyzji FIX / BACKLOG / SKIP.
- **REQUEST CHANGES**: co najmniej jeden otwarty CRITICAL lub HIGH na osiągalnej ścieżce.
- **NEEDS REWORK**: podejście wymaga przeprojektowania.
- **NEEDS PRODUCT DECISION**: główna uwaga to pytanie o zamierzone zachowanie. Kolejna runda review go nie rozstrzygnie.

Kiedy kończyć:

- Kolejną rundę uzasadnia tylko CRITICAL lub HIGH, także wprowadzony poprawką.
- Jeśli re-review znajduje już tylko braki w testach, tekstach i dokumentacji, daj APPROVE i wypisz je jako known gaps. Nie podnoś ich wagi.
- Po 2 rundach re-review bez APPROVE zaproponuj mniejszy zakres, osobną gałąź na resztę albo świadomą lukę.

## Re-review

1. Zakres to `git diff <HEAD z poprzedniej rundy>..HEAD` plus blast radius: miejsca wywołujące zmieniony kod i moduły zależne od tej samej reguły (stan, blokada, własność danych). Poprawka potrafi zepsuć moduł, którego diff nie pokazuje. Całości nie przeglądaj od nowa, bo prawie wszystkie nowe błędy w tych rundach pochodzą z samych poprawek.
2. Dla każdej poprzedniej uwagi podaj status: zamknięta, częściowo, otwarta. Sprawdź, czy nowy test padłby na kodzie sprzed poprawki.
3. Jeśli poprawka przebudowała mechanizm, przejrzyj cały ten mechanizm.

## Raport

Jeden plik na gałąź: `doc/code-reviews/RRRR-MM-DD-<gałąź>.md`, z datą pierwszej rundy i ukośnikiem zamienionym na myślnik. Kolejne rundy dopisujesz do niego, żeby było jasne, który raport obowiązuje.

```markdown
# Code Review: <zakres>

**Branch:** `<gałąź>`
**Werdykt (aktualny):** <werdykt ostatniej rundy>

---

## Runda 1 — RRRR-MM-DD

**Zakres:** full
**Reviewer:** <model>
**Werdykt:** APPROVE | REQUEST CHANGES | NEEDS REWORK | NEEDS PRODUCT DECISION
**Problemy:** X critical, Y high, Z medium, W low
**HEAD:** <sha>

### Ocena ogólna
Jedno lub dwa zdania. Co uruchomiono, a czego nie sprawdzono.

### [HIGH] H1 — <tytuł>
**Po ludzku:** jedno zdanie bez żargonu, co zobaczy lub straci użytkownik.
**Co:** `plik:linia` i problem.
**Kiedy:** jak realny użytkownik na to trafi. Odtworzone | z czytania kodu.
**Poprawka:** kierunek w jednym zdaniu. Kod tylko, gdy rozwiązanie nie jest oczywiste.
**Dotyczy:** [T2.2](../plans/<slug>/backlog.md) (jeśli gałąź realizuje zadania z backlogu)

### Medium i low
Krótka lista: M1, L1…, z oznaczeniem kandydatów na known gap.
```

Runda re-review ma `## Runda N — data` i te same pola, a `Zakres` brzmi `diff <sha>..<sha> (+ blast radius: <moduły>)` i dochodzi `**Status poprzednich:** H1 zamknięta, H2 otwarta`. Zaktualizuj `Werdykt (aktualny)` na górze pliku.

Jeśli zlecenie mówi, żeby nie zapisywać raportu, oddaj tę samą treść w odpowiedzi. Na końcu podaj ścieżkę raportu, werdykt i liczby.

$ARGUMENTS
