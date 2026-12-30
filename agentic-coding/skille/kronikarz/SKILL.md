---
name: kronikarz
description: 'Prowadzi kronikę gałęzi w doc/history/: decyzje i ich powody, świadome luki, pułapki, testy. Tryb `live` dopisuje w trakcie pracy, tryb `close` domyka kronikę przed scaleniem (Digest, backlog, indeks, commit). Użyj przy pracy na gałęzi w repo, które ma doc/history/.'
argument-hint: "[live|close] [opcjonalny komentarz]"
---

# Kronikarz

Kronika zapisuje to, czego nie da się odtworzyć z kodu i gita: dlaczego wybrano to rozwiązanie, co odrzucono, czego świadomie nie zrobiono, co się okazało po drodze, co rozstrzygnął właściciel i jak to sprawdzono.

Test dla każdego zdania: czy następny agent odtworzy to z kodu, diffa albo `git log`? Jeśli tak, nie zapisuj. Listy plików, sygnatury i opisy działania modułów zestarzeją się przy pierwszej przebudowie i wprowadzą kogoś w błąd.

Pisz po polsku, w czasie przeszłym, jako decyzje („wybraliśmy X, bo Y”), nie jako opis stanu („system robi X”). Starych kronik nie aktualizujesz, bo są zapisem chwili. Z długiego szukania błędu zostaje przyczyna i ostateczna poprawka, nie kolejne próby. Długość zależy od liczby decyzji: poprawka 150–500 słów, duża funkcja 800–2000. Pustych sekcji nie wstawiaj.

Plik: `doc/history/RRRR-MM-DD-<gałąź>.md`, ukośnik w nazwie gałęzi zamieniony na myślnik.

## Tryb `live` (domyślny, wykonawca)

1. Znajdź kronikę gałęzi albo utwórz ją ze szkieletu.
2. Do wpisów potrzebujesz `git log <gałąź źródłowa>..HEAD --oneline`, planu z `doc/plans/` i Digestów najwyżej 3 ostatnich kronik. Gałąź źródłową podaje plan albo instrukcje projektu; nie zawsze jest nią `main`.
3. Dopisz to, co przyniósł etap:
   - implementacja: cel, decyzje, pułapki, wiedza operacyjna,
   - sprawdzenie przez właściciela: wyniki testów i jego rozstrzygnięcia,
   - review: uwagi z decyzjami FIX / BACKLOG / SKIP,
   - ponowny test po poprawkach.

Ten tryb nie zmienia `doc/backlog.md` ani indeksu i nie commituje sam z siebie. Plik kroniki commituje wykonawca razem ze swoją pracą.

## Tryb `close` (manager, a przy pracy bez managera ten sam agent)

1. **Sprawdź kompletność.** Testy mają wyniki, uwagi z review mają decyzje, każdy SKIP ma cztery pola, nie ma TODO. Gdy czegoś brakuje, uzupełnij z raportów i commitów. Jeśli się nie da, wróć do wykonawcy. Nie dopisuj wyników, których nikt nie sprawdził.
2. **Usuń to, co da się odtworzyć z repo.**
3. **Napisz Digest** na górze. Następni czytelnicy czytają domyślnie tylko jego, więc najwyżej ok. 200 słów.
4. **Dopisz `Manager close`.**
5. **Zaktualizuj `doc/backlog.md`**, jeśli istnieje: nowe pozycje z decyzji BACKLOG, a zrobione jako `[x]` z datą do „Ukończone (ostatnie 10)”, usuwając najstarsze ponad 10.
   `- [ ] [TYPE] opis — [kronika](history/RRRR-MM-DD-<gałąź>.md)`, gdzie TYPE to `DEBT`, `TASK` albo `BUG`.
6. **Dodaj wiersz do `doc/history/README.md`:**
   `| RRRR-MM-DD | [Tytuł](plik.md) | typ | \`gałąź\` |`
   Tytuł do 15 słów, bez streszczenia, bo ten indeks każdy agent czyta w całości.
7. **Commit** `docs(kronika): close <slug> — <opis>`, tylko z plikami kroniki, backlogu i indeksu.

Gdy równolegle pracuje kilka gałęzi, kroki 5 i 6 robi manager po scaleniu, na gałęzi integracyjnej. Te dwa pliki zmieniane na dwóch gałęziach naraz zawsze dają konflikt.

`Merge SHA` uzupełnia się po scaleniu. Samo scalenie nie należy do tego skilla.

## Szkielet

Przy małej poprawce wystarczą metadane, Digest, Cel, przyczyna z poprawką (jako jedna decyzja), Testy i Manager close.

```markdown
# <Tytuł zmiany>

**Data startu:** RRRR-MM-DD
**Branch:** `<gałąź>`
**Typ:** feature | bugfix | refaktor | faza
**Status:** 🚧 W trakcie | ✅ Closed

## Digest

**Co:** <1–2 zdania, co się zmienia dla użytkownika lub systemu>
**Kluczowe decyzje:** <3–6 jednolinijkowych>
**Known gaps / SKIP:** <jednolinijkowo albo „brak”>
**Werdykt:** CR <werdykt albo „nie było”> · QA <wynik> · <N> testów

## Cel
Po co powstała ta gałąź. Przy błędzie: objaw widziany przez użytkownika.

## Decyzje

### Decyzja 1: <nazwa>
**Kontekst:** <co wymusiło decyzję; zadanie T2.1, jeśli dotyczy>
**Wybór:** <co wybrano>
**Alternatywy:** <co odrzucono i dlaczego>
**Konsekwencje:** <co z tego wynika dla dalszej pracy>
**Commit:** <sha>

### Dyspozycja usera: <temat>
<co właściciel rozstrzygnął, czego nie chciał i dlaczego>

## Known gaps
- <czego świadomie nie zrobiono i dlaczego>

## Pułapki
- <nieoczywiste zachowanie narzędzia, API lub środowiska>

## Wiedza operacyjna
- <czego nie ma w repo: gdzie ustawić zmienne, ręczne kroki wdrożenia, kolejność migracji>

## 🧪 Testy

### Test 1: <nazwa>
**Setup:** <przygotowanie>
**Kroki:** <1, 2, 3>
**Acceptance:** <co powinno być widać>
**Wynik:** ✅ Pass | ⚠️ Partial | ❌ Fail, <kto sprawdził: agent czy właściciel>
**Poprawka i re-test:** <przyczyna, commit, wynik; tylko gdy był fail>

## Code review findings + decyzje
Raport: [<nazwa>](../code-reviews/RRRR-MM-DD-<gałąź>.md) · Werdykt: <…> · X critical / Y high / Z medium / W low

### [HIGH] H1 — <tytuł>
**Decyzja:** FIX (commit <sha>) | BACKLOG (link) | SKIP

Przy SKIP:
**Impact:** <kogo i jak często to dotknie>
**Koszt:** <ile kosztuje naprawa>
**Rationale:** <dlaczego teraz nie>
**Re-evaluate gdy:** <co zmieni decyzję>

## Odchylenia od planu
<co poszło inaczej i dlaczego>

## Manager close
**Data finalizacji:** RRRR-MM-DD
**Code review werdykt:** <werdykt i link albo „bez review, bo…”>
**User QA:** <wynik albo „nie było potrzebne, bo…”>
**Manager sign-off:** OK do merge
**Merge SHA:** <po scaleniu>
```

Znacznik `🧪` zostaje tylko przy sekcji testów, bo po nim zbiera się scenariusze do regresji. Decyzja trudna do cofnięcia i zaskakująca dostaje dodatkowo ADR w `doc/decisions/`, a kronika do niego linkuje. Linki względne, w zwykłym Markdownie.

$ARGUMENTS
