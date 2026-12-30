# Start — jak pracujesz z metodologią

To jedyny przewodnik, którego potrzebujesz, żeby zacząć. Opisuje **proces** — kto co robi, kiedy Ty wchodzisz do gry, jak prowadzisz pracę od pomysłu do gotowej zmiany. Szczegóły wykonawcze każdego etapu żyją w skillach (to spakowane przepisy na konkretny etap pracy — odpalasz je wpisując `/nazwa`, np. `/code-manager`). Agent zna te skille i sam po nich prowadzi. Ten dokument jest po to, żebyś **rozumiał** proces, nie żebyś go pamiętał.

## Co to jest i po co

Pracujesz nad kodem z pomocą AI. Model AI ma dwa ograniczenia, które kształtują cały sposób pracy. Po pierwsze — jest najbystrzejszy na początku rozmowy i gubi się, gdy rozmowa robi się długa. Po drugie — nie pamięta nic z poprzedniej rozmowy; każda nowa sesja zaczyna od zera.

Metodologia bierze to pod uwagę. Wszystko, co ważne (decyzje, ustalenia, plany, słownik projektu), trzymamy w plikach na dysku — nie w pamięci rozmowy. Pracę dzielimy na krótkie, samodzielne etapy, żeby każdy mieścił się w tym „bystrym" oknie. A jakości pilnuje nie jeden agent, tylko zespół: jeden pisze kod, drugi go sprawdza, a Ty testujesz efekt i decydujesz, co jest dobre.

W praktyce nie robisz tego ręcznie. Odpalasz agenta-**Managera**, który prowadzi cały proces: planuje, rozdziela pracę, sprawdza efekt, zleca przegląd kodu, scala zmiany i porządkuje dokumentację. Ty zostajesz przy tym, co tylko Ty możesz zrobić — oceniasz efekt na żywej aplikacji i podejmujesz decyzje.

## Trzej aktorzy

**Ty — właściciel produktu.** Nie musisz czytać kodu. Twoja rola to podejmować decyzje i oceniać efekt: czy to działa, czy wygląda dobrze, czy o to Ci chodziło. Masz ostatnie słowo przed każdą zmianą, której nie da się łatwo cofnąć.

**Manager — agent, który prowadzi proces.** Sam nie pisze kodu produktu. Planuje pracę, uruchamia agentów-wykonawców i przekazuje im zadania, sam sprawdza, co się da, zleca przegląd gotowego kodu, tłumaczy techniczne uwagi na ludzki język, scala zmiany i porządkuje dokumentację. Działa autonomicznie — rozmawia z wykonawcami bezpośrednio, więc Ty nie pośredniczysz w przekazywaniu wiadomości.

**Executorzy — agenci wykonawczy.** To oni piszą kod. Manager uruchamia ich w tle i dobiera odpowiedniego wykonawcę do skali zadania. Każdy dostaje plan, czyta odpowiednie pliki, pisze kod i testy, a potem raportuje, co i jak sprawdził. Raportują do Managera, nie do Ciebie.

## Kiedy praca czeka na Ciebie

Domyślnie praca zatrzymuje się na Ciebie **raz, na końcu**. Commity, scalanie i zwykłe wdrożenia Manager robi sam.

**Bramka na końcu.** Dostajesz krótką listę scenariuszy: co kliknąć i czego się spodziewać. Są na niej tylko rzeczy nowe albo zmienione, których Manager nie mógł sprawdzić sam. Przy każdej zaznaczasz: działa, nie działa albo pominięte, i możesz dopisać uwagę. Poprawki wracają do Ciebie tylko w tych miejscach, których dotknęły. Gdy nie ma czego sprawdzać, bramki nie ma.

**Pytanie przed czymś poważnym.** Manager zatrzymuje się i pyta przed dużym wdrożeniem (szeroki skutek na produkcji, migracja danych, płatności, uprawnienia, wydanie do użytkowników), przed wysłaniem czegokolwiek do ludzi, przed usunięciem, którego nie da się cofnąć, i przy decyzji, która zmienia produkt.

**Zmiany ryzykowne mają więcej przystanków.** Gdy praca dotyka logowania, uprawnień, płatności albo danych klientów, przystanki są trzy: najpierw sprawdzasz działanie, potem decydujesz o uwagach z przeglądu kodu (**napraw teraz**, **zapisz na później** albo **świadomie pomiń**), a jeśli coś było naprawiane, sprawdzasz te miejsca jeszcze raz. Jeśli scalenie od razu trafia na produkcję, Manager pyta też o zgodę na nie.

Przegląd kodu nie kręci się w kółko: po dwóch rundach poprawek bez zgody Manager zmniejsza zakres albo zapisuje świadomą lukę.

## Trzy ścieżki — wybierz wg skali

Wszystko zaczyna się od jednego pytania: jak duże jest to, co chcesz zrobić.

### Mały task

**Kiedy:** pojedyncza zmiana o jasnym celu — poprawka błędu, drobny refactor, mała funkcja. Typowo 1-3 pliki. Jeśli **nie jesteś pewien, czy to mały task — to nie jest mały task** (idź do dużej inicjatywy).

1. **Ty:** wpisujesz `/code-manager` i mówisz, co chcesz zmienić.
2. **Manager:** ocenia skalę, pisze plan pracy i uruchamia agenta-wykonawcę z tym planem.
3. **Executor:** czyta plan i pliki, pisze kod i testy, raportuje Managerowi.
4. **Manager:** sprawdza działanie, w razie potrzeby zleca przegląd kodu i daje Ci krótką bramkę, jeśli jest co sprawdzić.
5. **Ty:** przechodzisz bramkę. Potem Manager scala zmianę i porządkuje dokumentację.

Dla prawdziwego drobiazgu (literówka, jednoplikowa poprawka) nie musisz uruchamiać całego procesu — powiedz agentowi wprost, sprawdź wynik, gotowe.

### Duża inicjatywa

**Kiedy:** nowy moduł, duża funkcja, refactor dotykający wielu miejsc, praca na kilka dni. Cel nie jest oczywisty — trzeba go najpierw dobrze przemyśleć. Sygnał: „to wprowadza nowe pojęcie", „to zmienia sposób, w jaki dane przechodzą przez system".

Tu nie skaczesz od razu do pisania kodu. Najpierw plan, potem audyt planu, dopiero potem realizacja — etap po etapie.

1. **Ty:** `/grill` — agent przesłuchuje Twój pomysł pytaniami, aż oboje rozumiecie problem **tak samo**. To najważniejszy krok; nie skracaj go.
2. **Ty:** `/to-prd` — agent spisuje ustalenia w dokument docelowy: opis celu plus podział na cienkie, samodzielne etapy (każdy da działającą wartość).
3. **Ty:** `/critical-prd-review` — inny agent audytuje ten dokument i szuka luk (bezpieczeństwo, skala, architektura), zanim powstanie kod. Poprawiasz, aż plan jest czysty. Tanie minuty tutaj oszczędzają godziny przepisywania kodu później.
4. **Ty:** `/code-manager` — Manager bierze pierwszy etap: najpierw sam rozpisuje go na konkretne zadania z kryteriami ukończenia (robi to komendą `/to-tasks` — Ty jej nie wpisujesz), a potem prowadzi etap przez pełen cykl małego taska (plan → kod → sprawdzenie i przegląd → Twoja bramka → scalenie).
5. Powtarzasz krok 4 dla kolejnych etapów, aż całość jest gotowa.

```mermaid
flowchart TD
    A["Pomysł"] --> B["/grill<br/>przesłuchanie pomysłu"]
    B --> C["/to-prd<br/>dokument docelowy + etapy"]
    C --> D["/critical-prd-review<br/>audyt planu"]
    D -->|"są luki"| C
    D -->|"plan czysty"| E["/code-manager<br/>realizacja etapu"]
    E --> F{"Twoja bramka<br/>na końcu etapu"}
    F --> G["Etap scalony"]
    G -->|"kolejny etap"| E
    G -->|"ostatni etap"| H["Gotowe"]
```

### Bug

**Kiedy:** coś działa źle, a nie wiadomo dlaczego. Gdyby przyczyna była oczywista, poprawka też byłaby trywialna.

1. **Ty:** `/diagnose` i opisujesz objaw — co się dzieje, kiedy, na jakich danych.
2. **Executor:** buduje szybki, powtarzalny sposób wywołania błędu. To najważniejszy krok — bez tego naprawianie to zgadywanie.
3. **Executor:** stawia hipotezy, testuje je po kolei, znajduje prawdziwą przyczynę (nie tylko objaw).
4. **Executor:** naprawia i dodaje test, który złapie ten błąd, gdyby wrócił.
5. **Ty:** sprawdzasz, że objaw zniknął.

Jeśli buga prowadzisz przez `/code-manager` (bo chcesz przegląd i porządek w dokumentacji), po naprawie wchodzi ten sam cykl co przy małym tasku.

## Co się dzieje w środku, gdy Manager prowadzi etap

Każdy „pełen cykl" z powyższych ścieżek — czy to mały task, czy jeden etap dużej inicjatywy — wygląda w środku tak samo (przebieg domyślny):

1. **Plan.** Manager pisze plan pracy. Przy dużej inicjatywie najpierw rozpisuje etap na konkretne zadania (`/to-tasks`).
2. **Kod.** Manager uruchamia executora z planem. Executor pisze kod i testy, prowadzi na bieżąco kronikę (zapis decyzji — `/kronikarz`) i raportuje, co sprawdził.
3. **Sprawdzenie.** Manager sam uruchamia testy i aplikację. Poprawki wracają do executora.
4. **Przegląd kodu.** Przy zmianach fundamentu (dane, bezpieczeństwo, wspólny rdzeń) i na końcu większej całości Manager odpala `/critical-code-review` w świeżym, niezależnym agencie — ktoś inny niż autor szuka słabych punktów. Drobna, łatwo odwracalna zmiana z testami tego nie potrzebuje.
5. **Decyzje o uwagach.** Przy każdej Manager wybiera: napraw teraz / zapisz na później / świadomie pomiń. Do Ciebie trafiają te, które zmieniają zachowanie produktu. Naprawy robi executor, a ich przegląd obejmuje tylko poprawki (nie cały kod od nowa — maksymalnie dwie rundy).
6. **Twoja bramka.** Klikasz scenariusze, których Manager nie mógł sprawdzić sam. Po poprawkach wracają tylko te, których dotknęły.
7. **Zamknięcie.** Manager finalizuje kronikę (`/kronikarz close`), aktualizuje listę zadań i scala zmianę. Przed dużym wdrożeniem najpierw pyta Ciebie.

```mermaid
flowchart TD
    A["Manager: plan<br/>(inicjatywa: /to-tasks rozpisuje etap)"] --> B["Executor pisze kod i testy<br/>+ kronika"]
    B --> C{"Manager sprawdza<br/>działanie"}
    C -->|"popraw"| B
    C -->|"zmiana fundamentu<br/>albo koniec całości"| D["/critical-code-review<br/>świeży agent przegląda kod"]
    C -->|"drobna zmiana"| G
    D -->|"naprawy"| F["Executor poprawia<br/>przegląd tylko poprawek"]
    D -->|"bez napraw"| G{"Twoja bramka<br/>(jeśli jest co sprawdzić)"}
    F --> G
    G -->|"popraw"| B
    G -->|"ok"| H["/kronikarz close<br/>zapis zmian i decyzji"]
    H --> J["Zmiana scalona"]
```

## Nie musisz tego pamiętać

Nie odtwarzaj tego schematu z pamięci. W praktyce wpisujesz `/code-manager` i mówisz, co chcesz osiągnąć — agent zna proces. Sam rozpozna skalę, wskaże brakujący krok („zacznijmy od `/grill`") i poprowadzi Cię dalej, punkt po punkcie. Ten dokument jest po to, żebyś rozumiał, **dlaczego** proces wygląda tak, jak wygląda, i wiedział, kiedy będziesz potrzebny.

## Wariant dwóch okien

Domyślnie Manager rozmawia z wykonawcami sam i Ty nic nie przenosisz między oknami. Jeśli wolisz prowadzić wykonawcę w osobnym oknie albo w innym narzędziu, Manager sformatuje każdą wiadomość jako gotowy blok do wklejenia — to tryb awaryjny, nie domyślny.

## Dalej

- [02-zasady-metodologii.md](./02-zasady-metodologii.md) — zasady, które stoją za tym procesem (dlaczego krótkie sesje, dlaczego cienkie etapy, dlaczego efekt ocenia człowiek).
- [03-pliki-projektu.md](./03-pliki-projektu.md) — co leży na dysku: słownik projektu, lista zadań, plany, kroniki, decyzje.
- [07-instalacja.md](./07-instalacja.md) — jak zainstalować skille.
