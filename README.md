# Muzeum błędów AI

Wspólne, publiczne repozytorium przedmiotu **Istota informatyki** (Akademia Górnośląska, I rok). Zbieramy tu przypadki, w których narzędzie AI podało błędną odpowiedź, a błąd dało się sprawdzić.

Nie trzeba umieć programować. Całą pracę robisz w przeglądarce, na stronie GitHuba. Muzeum jest publiczne: tekst może przeczytać osoba spoza grupy, więc pisz tak, żeby dało się go zrozumieć bez dopowiedzenia z zajęć.

## Po co jest to muzeum

Model językowy potrafi napisać płynne, pewne zdanie, które jest fałszywe. Sam ton odpowiedzi niczego nie dowodzi. Muzeum uczy innego nawyku: zatrzymać się przy konkretnym fragmencie, pokazać, co jest nie tak, sprawdzić to w źródle i zapisać poprawny wniosek oraz sposób, jak nie powtórzyć pomyłki.

Przypadki są materiałem do **pytań scenariuszowych** na zaliczeniu (**efekt K3**: krytyczna ocena wyników AI). Pytanie może wyglądać jak skrócony eksponat: dostajesz prompt i fragment odpowiedzi albo cudzy opis błędu. Trzeba wskazać błąd, sposób sprawdzenia i poprawny wniosek. Dlatego opis w muzeum ma być na tyle konkretny, żeby dało się z niego ułożyć takie pytanie.

Muzeum nie jest rankingiem narzędzi ani zbiorem anegdot w stylu „AI powiedziało coś dziwnego”. Liczy się błąd, który da się wykazać.

## Kto dodaje przypadek

- **W trakcie semestru** zgłaszasz przypadek **indywidualnie**: jeden nick, jeden plik, jeden pull request.
- **W ćwiczeniu 6** grupa **trzyosobowa** dodaje przypadek **po peer review**. Najpierw grupa czyta swój opis: czy widać błąd, czy źródło da się sprawdzić, czy nie ma danych osobowych. Dopiero potem **jedna osoba** składa pull request. W polu autora są trzy nicki. Grupa nie wysyła trzech zgłoszeń z tym samym przypadkiem.

Termin oddania podaje prowadzący na zajęciach. W jednym pull requeście ma być jeden przypadek. Kolejny przypadek to nowy plik i nowy pull request.

## Jak dodać przypadek w przeglądarce

Ścieżka jest zawsze taka sama: **fork** (kopia repozytorium na Twoim koncie), nowy plik w katalogu `eksponaty/`, potem **pull request** (prośba, żeby prowadzący dołączył ten plik do wspólnego muzeum; dalej: PR).

Zanim klikniesz, przeczytaj [szablon](eksponaty/_SZABLON.md), [kategorie](KATEGORIE.md) i [przykład](eksponaty/000-przyklad.md). Przykład pokazuje wypełniony układ. Tego samego rachunku nie zgłaszaj jako własnego eksponatu.

Nazwy przycisków poniżej są po angielsku, tak jak w domyślnym interfejsie GitHuba. Jeśli masz interfejs po polsku, szukaj tego samego miejsca na stronie.

1. Wejdź na https://github.com/StanislawDrosio/muzeum-bledow-ai i zaloguj się (**Sign in**). Konto na GitHubie jest darmowe.
2. W prawym górnym rogu kliknij **Fork**, potem **Create fork**. Zostaw proponowaną nazwę. Powstanie kopia na Twoim koncie, pod adresem w rodzaju `https://github.com/TWOJ-LOGIN/muzeum-bledow-ai`.
3. Sprawdź, że jesteś na **swojej** kopii. Pod tytułem widać napis „forked from StanislawDrosio/muzeum-bledow-ai”, a w adresie jest Twój login, nie `StanislawDrosio`.
4. Jeśli kopia powstała już wcześniej, najpierw kliknij **Sync fork**, a potem **Update branch**. Dzięki temu pracujesz na aktualnej wersji muzeum. Przy pierwszym forku tego kroku nie ma.
5. Otwórz katalog `eksponaty`, a w nim plik `_SZABLON.md`. Kliknij **Raw**, zaznacz całą treść i skopiuj ją. Nie klikaj ołówka na szablonie: szablonu się nie edytuje.
6. Wróć do katalogu `eksponaty` na swojej kopii. Nad listą plików kliknij **Add file**, a potem **Create new file**.
7. W polu nazwy (obok `eksponaty/`) wpisz plik według wzoru `nick-krotki-tytul.md`. Małe litery, bez spacji, bez polskich znaków, myślnik zamiast spacji, na końcu `.md`. Przykład: `ola-k-zle-zrodlo.md`. Nie używaj nazwy `000-przyklad.md` ani `_SZABLON.md`. Numeru z przodu nie zgaduj: numer w indeksie nadaje prowadzący przy przyjęciu zgłoszenia.
8. Wklej szablon, uzupełnij wszystkie pola i usuń blok zaczynający się od słowa „Instrukcja:” oraz wszystkie linie zaczynające się od `Podpowiedź:`. Nagłówki zostaw. Pierwszą linię (`# Tytuł`) zamień na tytuł eksponatu.
9. Kliknij **Commit changes…**. W tytule zapisu napisz krótko, czego dotyczy przypadek, na przykład `Dodaję eksponat: złe źródło o ustawie`. Zostaw opcję zapisu na gałęzi `main` swojej kopii (**Commit directly to the `main` branch**). Potwierdź **Commit changes**. To jest zapis na Twojej kopii, nie od razu w muzeum.
10. GitHub pokaże pasek z przyciskiem **Compare & pull request**. Kliknij go. Jeśli paska nie ma, na stronie swojej kopii kliknij **Contribute**, a potem **Open pull request**.
11. Sprawdź kierunek. Po lewej stronie (**base**) ma być `StanislawDrosio/muzeum-bledow-ai` i gałąź `main`. Po prawej (**compare**) Twoja kopia i gałąź `main`. Lewa strona to miejsce, do którego proponujesz zmianę. Jeśli po lewej widać Twój login, ustaw bazę na repozytorium prowadzącego i dopiero wtedy idź dalej.
12. Tytuł PR niech będzie taki jak tytuł eksponatu. W opisie pojawi się [szablon zgłoszenia](.github/PULL_REQUEST_TEMPLATE.md): oświadczenie o użyciu AI i lista kontrolna. Jeśli pole opisu jest puste, skopiuj treść tego pliku ręcznie. Uzupełnij oświadczenie. Zaznaczaj tylko te punkty, które są prawdziwe.
13. Kliknij **Create pull request**.

Od tej chwili rozmowa o przypadku jest w tym PR. Nie wysyłaj tego samego pliku drugi raz.

### Poprawki

Gdy prowadzący poprosi o zmiany, nie zakładaj nowego forka i nie otwieraj drugiego PR. Na swojej kopii otwórz ten sam plik, kliknij ołówek (**Edit this file**), popraw treść i zrób kolejny **Commit changes** na tej samej gałęzi. Ten sam PR zaktualizuje się sam.

### Ćwiczenie 6

Peer review robicie w grupie, zanim powstanie PR. Przy czytaniu cudzego opisu sprawdźcie trzy rzeczy: czy widać, co model powiedział źle; czy źródło da się otworzyć albo przeliczyć bez autora; czy w pliku nie ma danych osobowych. Do PR trafia wersja po tych uwagach. W opisie PR napiszcie, że to ćwiczenie 6, podajcie trzy nicki i jednym zdaniem, co zmieniliście po uwagach kolegów. Na GitHubie klika jedna osoba.

## Zasady

- **Język opisów to polski.** Jeden przypadek to jeden plik Markdown w `eksponaty/`.
- **Autor podaje nick, nie imię i nazwisko.** Nick może być wymyślony. Nie wpisuj numeru albumu, adresu e-mail, telefonu, PESEL-u ani loginu z innego serwisu, jeśli po tym zestawieniu da się rozpoznać osobę.
- **Bez danych osobowych osób trzecich.** Jeśli były w prompcie albo w odpowiedzi, zastąp je opisem („imię koleżanki”, „nazwa firmy”) albo nie zgłaszaj tego przypadku. Nie wklejaj prywatnej korespondencji.
- **Bez zrzutów ekranu, na których widać imiona, nazwiska, twarze, awatary albo adresy.** Domyślnie wklejasz fragment jako tekst. Obraz dodaj tylko wtedy, gdy bez niego błędu nie widać (na przykład zły wykres). Najpierw wytnij z niego wszystko poza odpowiedzią modelu.
- **Bez kluczy API, haseł, tokenów i ciasteczek sesji.** Jeśli taki sekret trafił do pliku, nie otwieraj PR. Napisz do prowadzącego. Samo skasowanie linii w następnym zapisie nie wymazuje sekretu z historii.
- **Każdy dodany plik ma mieć poniżej 5 MB.**
- **Błąd ma być prawdziwy i sprawdzony.** Wklej prompt i fragment odpowiedzi tak, jak były. Jeśli skracasz, napisz o tym. Jeśli odtwarzasz prompt z pamięci, napisz o tym w pierwszym zdaniu pola i nie dopisuj szczegółów, których nie pamiętasz. Nie wymyślaj cytatu z modelu.
- **Nie edytuj** pliku `README.md`, szablonu `_SZABLON.md`, przykładu `000-przyklad.md` ani eksponatów innych osób. Indeks poniżej uzupełnia prowadzący po przyjęciu PR.
- **Kategoria „uprzedzenie”** opisuje błąd modelu. Nie jest miejscem na obelgi ani na wskazywanie konkretnych osób. Cytuj tylko tyle, ile potrzeba, żeby błąd był widoczny. Szerzej: [KATEGORIE.md](KATEGORIE.md).

## Jak przegląda prowadzący

Prowadzący czyta plik i opis PR, w tej kolejności:

1. Czy oświadczenie o użyciu AI jest uzupełnione i czy lista kontrolna zgadza się z plikiem.
2. Czy szablon jest wypełniony: jest prompt, fragment odpowiedzi, wskazanie błędu, źródło i poprawny wniosek.
3. Czy źródło da się powtórzyć. Link ma się otwierać, a rachunek ma dać się przeliczyć. Samo „wydaje mi się” nie wystarcza.
4. Czy kategoria pasuje do opisów w [KATEGORIE.md](KATEGORIE.md).
5. Czy zgłoszenie trzyma się zasad: nick, brak danych osobowych, brak wizerunku osób trzecich, brak sekretów, pliki poniżej 5 MB.
6. Czy z eksponatu da się ułożyć pytanie scenariuszowe (efekt K3) bez dopowiadania z pamięci autora.

Są trzy zakończenia:

- **Poprawki.** PR zostaje otwarty. Uwagi są w komentarzu. Poprawiasz ten sam plik na swojej kopii.
- **Przyjęcie.** Prowadzący scala PR do `main` i dopisuje wiersz w indeksie. Może poprawić nazwę pliku, drobną literówkę albo układ indeksu. Sensu obserwacji nie zmienia bez rozmowy w PR.
- **Odrzucenie.** PR zostaje zamknięty bez scalenia, z podanym powodem. Tak kończą się zgłoszenia bez źródła, z wymyślonym cytatem, będące kopią przykładu `000` bez własnego sprawdzenia, albo łamiące zasady danych i sekretów.

Nick zostaje w muzeum. Na teście scenariusz nie musi podawać autora.

## Indeks eksponatów

W tabeli jest na razie tylko przykład dydaktyczny. Zgłoszeń studenckich jeszcze nie ma. Kolejny wiersz dopisuje prowadzący po scaleniu PR. Tej tabeli nie edytuj w swoim zgłoszeniu.

| Plik | Tytuł | Kategoria | Autor | Data |
| --- | --- | --- | --- | --- |
| [000-przyklad.md](eksponaty/000-przyklad.md) | Przykład: dostępność 99,99% to około 52,6 minuty przestoju w roku, nie około 5 minut | błąd obliczeniowy | przykład | 2026-12-06 |

## Pliki w tym repozytorium

| Plik | Po co jest |
| --- | --- |
| [eksponaty/_SZABLON.md](eksponaty/_SZABLON.md) | Pusty wzór. Kopiujesz jego treść do nowego pliku. |
| [eksponaty/000-przyklad.md](eksponaty/000-przyklad.md) | Jeden wypełniony przykład. Widać w nim rachunek i oznaczenie, że to nie jest zgłoszenie studenckie. |
| [KATEGORIE.md](KATEGORIE.md) | Co oznacza każda kategoria i jak wybrać jedną. |
| [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) | Oświadczenie o użyciu AI i lista kontrolna, które GitHub wstawia do opisu PR. |
