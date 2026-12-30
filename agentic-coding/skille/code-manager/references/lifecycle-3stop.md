# Koniec pracy nad gałęzią

Jedyne źródło tej procedury. Plany mają krótki skrót i link tutaj.

## Który przebieg obowiązuje

- **Lekki (domyślny).** Jedna bramka u właściciela na końcu całości.
- **3-STOP.** Tylko gdy zmiana dotyka logowania, uprawnień, płatności albo danych klientów.

Decyduje rodzaj zmiany. Starsze plany mają wklejony 3-STOP niezależnie od ryzyka; jeśli zmiana nie dotyka tych czterech obszarów, idź przebiegiem lekkim. Ostrzejsza zasada z instrukcji projektu wygrywa.

## Przebieg lekki

1. **Wykonawca** kończy kod i testy, commituje na swojej gałęzi, uzupełnia `/kronikarz live` i raportuje managerowi: co zrobione, co sprawdzone i jak, odchylenia od planu, propozycje do backlogu.
2. **Manager** sprawdza działanie sam: testy, uruchomiona aplikacja, zrzuty.
3. **Review** świeżym subagentem, jeśli zmiana dotyka fundamentu albo kończy większą całość. Manager decyduje FIX / BACKLOG / SKIP, wykonawca poprawia, świeży recenzent sprawdza poprawki.
4. **Bramka** u właściciela: jeden plik HTML, tylko nowe lub zmienione scenariusze, których manager nie mógł sprawdzić. Gdy nie ma takich scenariuszy, nie ma bramki.
5. `/kronikarz close`, scalenie i push. Przy dużym wdrożeniu manager najpierw pyta właściciela.

## Przebieg 3-STOP

### STOP #1: właściciel sprawdza działanie

Wykonawca kończy jak w punkcie 1. Manager sprawdza sam, co może, i wystawia bramkę. Poprawki idą na tej samej gałęzi, a do ponownego sprawdzenia wracają tylko scenariusze, których dotknęły. Po 3 rundach bez postępu zmniejsz zakres.

### STOP #2: review i decyzje

Świeży subagent robi `/critical-code-review`. Manager przedstawia właścicielowi uwagi prostym językiem: skutek dla użytkownika i rekomendacja FIX / BACKLOG / SKIP. Właściciel zatwierdza zbiorczo albo zmienia pojedyncze. Drobiazgi bez wpływu na działanie manager rozstrzyga sam i tylko o nich informuje.

Po poprawkach ponowne review obejmuje same poprawki i to, na co mogły wpłynąć. Najwyżej 2 takie rundy, potem decyzja: mniejszy zakres albo świadoma luka. Nowy błąd CRITICAL wprowadzony poprawką zawsze uzasadnia kolejną rundę.

### STOP #3: ponowne sprawdzenie

Tylko gdy były poprawki, i tylko scenariusze, których dotknęły.

### Zamknięcie

`/kronikarz close`, potem scalenie. W tych czterech obszarach scalenie, które od razu trafia na produkcję, wymaga zgody właściciela, chyba że wcześniej wyraźnie powiedział „wdróż”.

## Kto czego nie robi

- **Wykonawca** nie robi review własnego kodu, nie scala, nie uruchamia `/kronikarz close` i nie zmienia wspólnych plików: `doc/backlog.md`, `doc/history/README.md`, `doc/plans/README.md`. Zmiany do nich podaje w raporcie. Wypycha swoją gałąź tylko, gdy plan tego wymaga.
- **Manager** nie poprawia kodu za wykonawcę i nie zleca weryfikacji poprawek ich autorowi: taka kontrola dawała fałszywe APPROVE.

## Wspólne pliki: na gałęzi czy po scaleniu

- Pracuje jedna gałąź: `/kronikarz close` aktualizuje backlog i indeks na niej, przed scaleniem.
- Pracuje kilka gałęzi: na gałęzi tylko kronika, a backlog i indeks manager aktualizuje po scaleniu, na gałęzi integracyjnej.

## Uwaga pominięta (SKIP)

Zapis w kronice ma cztery pola: Impact, Koszt, Rationale, Re-evaluate gdy. Dzięki nim następny recenzent nie otwiera sprawy od nowa.

## Skrót do planu

Przebieg lekki:

```markdown
## Koniec pracy (~/.claude/skills/code-manager/references/lifecycle-3stop.md, przebieg lekki)

Kod i testy gotowe → commit na gałęzi → /kronikarz live → raport do managera: co sprawdzone i jak, odchylenia, propozycje do backlogu. Bez review własnego kodu, bez scalania, bez zmian w doc/backlog.md i doc/history/README.md.
```

Przebieg 3-STOP:

```markdown
## Koniec pracy (~/.claude/skills/code-manager/references/lifecycle-3stop.md, przebieg 3-STOP: <obszar ryzyka>)

STOP #1 właściciel sprawdza działanie → STOP #2 review świeżym subagentem i decyzje FIX/BACKLOG/SKIP → STOP #3 ponowne sprawdzenie, jeśli były poprawki → raport do managera. Bez review własnego kodu, bez scalania, bez zmian w doc/backlog.md i doc/history/README.md.
```
