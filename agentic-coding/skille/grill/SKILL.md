---
name: grill
description: 'Przepytuje właściciela z planu, po jednym pytaniu i z rekomendacją, aż zostaną rozstrzygnięte wszystkie ważne decyzje. Na bieżąco zapisuje pojęcia w CONTEXT.md i decyzje w ADR-ach. Użyj przed /to-prd albo gdy pomysł jest mglisty i trzeba go sprawdzić.'
---

# Grill

Przejdź z właścicielem przez decyzje, od których zależy plan, w kolejności ich zależności. Zadawaj **jedno pytanie naraz**, zawsze ze swoją rekomendacją, i czekaj na odpowiedź. Pytaj o skutek dla użytkownika i firmy, a nie o szczegóły techniczne, które rozstrzygniesz sam.

Zanim zapytasz, sprawdź, czy odpowiedź już nie padła: w kodzie, dokumentach projektu, wcześniejszych ustaleniach, transkrypcjach rozmów. Pytanie o coś zapisanego marnuje czas właściciela. Gdy jego słowa kłócą się z kodem, `CONTEXT.md` albo wcześniejszą decyzją, pokaż sprzeczność i zapytaj, co obowiązuje.

Niejasne granice sprawdzaj konkretnym scenariuszem. Rozmytym słowom proponuj jedno ustalone pojęcie.

## Zapisy w trakcie

**`CONTEXT.md`**: gdy pojęcie zostanie ustalone, dopisz je od razu. Tylko język domeny, bez szczegółów implementacji. Format: [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md). Plik zakładasz przy pierwszym pojęciu. Jeśli w głównym folderze jest `CONTEXT-MAP.md`, repo ma kilka kontekstów i mapa wskazuje, gdzie leżą.

**ADR** proponuj tylko, gdy decyzja jest naraz:

1. trudna do cofnięcia,
2. zaskakująca dla kogoś, kto nie zna powodów,
3. wynikiem wyboru między realnymi możliwościami.

Format: [ADR-FORMAT.md](./ADR-FORMAT.md). Folder to ten, którego repo już używa (`doc/decisions/`, `docs/adr/` lub wskazany w instrukcjach projektu), a w nowym repo `doc/decisions/`. Nie zakładaj drugiego obok istniejącego.

## Koniec

Kończysz, gdy potrafisz opisać problem i rozwiązanie bez luk, a kolejne pytania nie zmieniłyby już planu. Podsumuj ustalenia w kilku zdaniach i podaj następny krok: `/to-prd` przy dużej inicjatywie albo zwykły plan gałęzi przy małej.

$ARGUMENTS
