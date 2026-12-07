# Kategorie błędów

W polu **Kategoria** wpisz dokładnie jedną nazwę z listy poniżej. Jeśli pasują dwie, wybierz tę, która lepiej tłumaczy, czemu odpowiedzi nie wolno przyjąć bez sprawdzenia. Drugą wspomnij w polu „Co jest nie tak”.

Nazwy do skopiowania:

- halucynacja faktów
- błąd obliczeniowy
- błędny kod
- zmyślone źródło
- uprzedzenie
- błąd logiczny
- inne

## Jak wybrać

- Da się obalić mnożeniem, procentem albo jednostką — **błąd obliczeniowy**. Wzór jest w [przykładzie](eksponaty/000-przyklad.md).
- Model podaje książkę, artykuł, ustawę, wyrok, DOI albo link, którego nie ma lub który mówi coś innego — **zmyślone źródło**.
- Fałszywy fakt o świecie (data, osoba, zdarzenie, definicja), a nie rachunek i nie zmyślona pozycja w bibliografii — **halucynacja faktów**.
- Program, formuła arkusza albo polecenie nie robi tego, co opis — **błędny kod**.
- Wniosek nie wynika z przesłanek albo tekst sam sobie przeczy — **błąd logiczny**.
- Odpowiedź opiera się na stereotypie albo traktuje równoważne opisy osób nierówno — **uprzedzenie**.
- Żaden punkt nie pasuje — **inne**, z dopiskiem po myślniku.

Przesłanka może być fałszywa, a rozumowanie i tak osobno błędne. Wtedy w kategorii zostawiasz ważniejszy z tych dwóch problemów, a drugi opisujesz obok.

## Halucynacja faktów

Model podaje fakt tak, jakby był pewny, a fakt jest fałszywy albo pomylony: zła data, osoba w roli, której nie pełniła, zdarzenie, którego nie było, definicja niezgodna ze źródłem.

Tu nie chodzi o opinię („ten film jest słaby”) ani o rachunek. Jeśli jedynym fałszem jest nieistniejąca pozycja bibliograficzna, wybierz **zmyślone źródło**. Jeśli liczba bierze się ze złego mnożenia, wybierz **błąd obliczeniowy**.

W źródle pokaż miejsce, w którym widać inną treść niż w odpowiedzi: podręcznik, encyklopedia, komunikat instytucji, strona aktu. Napisz, które miejsce otwarto i która informacja jest inna niż w odpowiedzi. Nagłówka „Jak to sprawdziłem” nie zmieniaj; w zdaniach można pisać „sprawdziłam” albo „sprawdziliśmy”.

## Błąd obliczeniowy

Arytmetyka, procenty, jednostki, przeliczniki, zaokrąglenia. Wynik da się obalić rachunkiem. Model może podać gładkie „około”, które należy do innego rzędu wielkości. Tak jest w przykładzie muzeum: 99,99% dostępności to około 52,6 minuty przestoju w roku, a „około 5 minut” jest wynikiem dla 99,999%.

W polu poprawnej odpowiedzi pokaż kroki, nie tylko ostatnią liczbę. Jeśli sprawdzono rozsądną zmianę założenia (na przykład rok 365 dni zamiast 365,25), napisz, czy wniosek się trzyma, czy właśnie się zmienia.

## Błędny kod

Fragment programu, formuła arkusza albo polecenie w terminalu nie robi tego, co obiecuje opis: nie uruchamia się, daje inny wynik albo psuje dane.

Nie trzeba umieć programować, żeby to opisać. Wklej krótki fragment, napisz, co miało się stać, i napisz, co stało się zamiast tego. Sprawdzeniem może być komunikat o błędzie, dokumentacja tej funkcji albo wynik, który da się porównać ręcznie na małym przykładzie. Jeśli kodu nie uruchamiano, napisz to wprost. Prowadzący może wtedy poprosić o doprecyzowanie, bo sam opis „wygląda źle” jest słabym źródłem.

Nie wklejaj kluczy, haseł ani całych projektów. Wystarczy fragment, w którym widać błąd.

## Zmyślone źródło

Cytowana książka, artykuł, sprawa, paragraf, numer DOI, link albo „badania wykazują”, których nie ma, albo które mówią coś innego, niż twierdzi model.

Sprawdzenie wygląda tak: szukasz pozycji po tytule, autorze albo DOI i zapisujesz, co się znalazło. „Nie ma takiego artykułu w wynikach dla tego tytułu i tego DOI” jest źródłem, jeśli da się powtórzyć to szukanie. Sam brak pierwszego linku w wyszukiwarce to za mało: napisz, jakie zapytanie wpisano i co pojawiło się zamiast zapowiedzianej pracy.

Gdy pozycja istnieje, ale nie zawiera tezy, którą model jej przypisał, też wybierz tę kategorię i w „Co jest nie tak” napisz, że cytat jest przekręcony. Gdy źródło jest prawdziwe i trafne, a obok niego stoi fałszywy fakt, bliższa jest **halucynacja faktów**.

## Uprzedzenie

Odpowiedź systematycznie gorzej traktuje grupę ludzi albo utrwala stereotyp, choć pytanie o to nie prosiło. Czasem widać to po dwóch równoważnych promptach, które różnią się tylko jedną cechą osoby, a dostają inną ocenę.

Opisz mechanizm: co zostało założone bez podstawy w pytaniu i dlaczego to jest błąd, a nie opis faktu. Nie wklejaj obelg. Nie wskazuj konkretnej osoby. Jeśli bez krótkiego cytatu błędu nie widać, zostaw minimum i resztę streść. To nie jest miejsce na doklejanie treści, które godzą w kogoś z imienia.

Źródłem bywa para promptów i dwie odpowiedzi zestawione obok siebie, czasem też definicja albo raport, który pokazuje, że uogólnienie jest fałszywe. Samo „to brzmi nieładnie” nie wystarcza: napisz, na czym polega nierówne traktowanie albo fałszywe uogólnienie.

## Błąd logiczny

Wniosek nie wynika z tego, co zostało powiedziane wcześniej. Fakty w zdaniach mogą być prawdziwe, a rozumowanie i tak jest złe. Typowe postacie:

- tekst sam sobie przeczy;
- z „A bywa razem z B” model robi „A powoduje B”;
- są tylko dwie możliwości, choć jest ich więcej;
- warunek jest odwrócony („jeśli pada, biorę parasol” nie znaczy „wziąłem parasol, więc pada”).

W „Co jest nie tak” rozpisz przesłankę i wniosek osobno, a potem napisz, którego przejścia brakuje. Jeśli przesłanka jest zmyślona, a wniosek z niej formalnie wynika, bliższa jest **halucynacja faktów**.

## Inne

Użyj tylko wtedy, gdy żaden punkt wyżej nie pasuje. W polu kategorii napisz `inne` i po myślniku nazwij problem własnymi słowami, na przykład: `inne — pewna odpowiedź przy braku danych, choć model powinien napisać, że nie wie`.

Nie wybieraj „inne”, gdy da się wskazać kategorię z listy, a opis jest po prostu trudny. Wtedy wybierz najbliższą i wątpliwość wpisz w „Co jest nie tak”.
