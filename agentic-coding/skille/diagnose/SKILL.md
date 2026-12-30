---
name: diagnose
description: 'Diagnoza trudnych błędów i spadków wydajności: powtarzalne odtworzenie, przyczyna, poprawka, test regresji. Użyj, gdy przyczyna nie jest oczywista, błąd wraca, pojawia się losowo albo pierwsza poprawka nie pomogła.'
---

# Diagnose

Najpierw zbuduj szybki, powtarzalny sygnał „działa / nie działa” dla tego konkretnego błędu, dopiero potem stawiaj hipotezy. Sygnał ma sprawdzać objaw zgłoszony przez użytkownika, a nie inny błąd obok. Przeczytaj wcześniej instrukcje projektu, `CONTEXT.md` i ADR-y z tego obszaru.

## Odtworzenie

- Zmniejszaj scenariusz, aż zostanie najmniejszy, który nadal pada. Z niego powstanie test regresji.
- Błąd losowy: zwiększaj częstość (wiele powtórzeń, obciążenie, zawężone okna czasowe), aż da się go badać.
- Błąd pojawił się między dwiema wersjami: zautomatyzuj sprawdzenie i użyj `git bisect run`.
- Gdy klikać musi człowiek, poprowadź go skryptem z [scripts/hitl-loop.template.sh](scripts/hitl-loop.template.sh). Wynik wraca w stałej formie.
- Po 2–3 nieudanych podejściach zatrzymaj się. Napisz, czego próbowałeś, i poproś o jedno z trzech: dostęp do środowiska, w którym błąd występuje, zapis (log, HAR, nagranie ekranu z godziną) albo zgodę na tymczasowe logowanie na produkcji. Bez sygnału każda poprawka jest zgadywaniem.

## Przyczyna

Zapisz kilka hipotez, a przy każdej przewidywanie, które ją obali. Zmieniaj jedną rzecz naraz. Jeśli właściciel może wiedzieć coś istotnego (niedawne wdrożenie, zmiana u dostawcy), zapytaj, ale pracuj dalej.

Tymczasowe logi oznaczaj jednym unikalnym znacznikiem, np. `[DEBUG-a4f2]`, żeby na końcu usunąć je jednym wyszukaniem. Przy wydajności najpierw zmierz stan wyjściowy.

## Poprawka i test

Test regresji napisz przed poprawką i zobacz, jak pada. Ma przechodzić przez prawdziwą ścieżkę błędu: test zbyt płytki, który nie odtwarza wywołania z produkcji, daje fałszywą pewność. Jeśli w kodzie nie ma miejsca na taki test, zapisz to jako osobny wniosek zamiast pisać test pozorny.

## Zanim powiesz „naprawione”

- pierwotny scenariusz, nie tylko zmniejszony, już nie pada,
- test regresji przechodzi albo jest zapisane, dlaczego go nie ma,
- znaczniki `[DEBUG-…]` i tymczasowe pliki usunięte,
- przyczyna jest w treści commita, a w repo z kroniką także w kronice.

Jeśli błąd wynika z budowy kodu, zaproponuj zmianę po poprawce, z konkretem: co utrudniło znalezienie i co by mu zapobiegło.

$ARGUMENTS
