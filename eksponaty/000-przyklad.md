# Przykład: dostępność 99,99% to około 52,6 minuty przestoju w roku, nie około 5 minut

> **To jest przykład dydaktyczny, nie zgłoszenie studenckie.** Nie opisuje konkretnej rozmowy z nazwanym modelem i nie jest zapisem sesji. Pokazuje typ błędu, który da się przeliczyć: hasło „około 5 minut” należy do dostępności 99,999% (pięć dziewiątek), a nie do 99,99% (cztery dziewiątki). Nie zgłaszaj tego samego rachunku jako własnego eksponatu.

## Tytuł

Przykład: dostępność 99,99% to około 52,6 minuty przestoju w roku, nie około 5 minut.

## Autor (nick)

przykład

## Data

2026-12-06

Data dodania przykładu do muzeum, nie data rozmowy z modelem.

## Narzędzie AI i wersja (jeśli znana)

Nie dotyczy konkretnego narzędzia ani wersji. To ilustracja typu błędu, nie cytat z sesji. Wersja: nieznana, bo sesji nie było.

## Kategoria

błąd obliczeniowy

## Prompt

Ilustracja pytania, nie zapis wysłanej wiadomości:

> Ile minut w roku usługa może nie działać, jeśli obiecuje dostępność 99,99%?

## Odpowiedź AI (fragment)

Ilustracja typowej pomyłki, nie cytat z konkretnego modelu:

> Około 5 minut.

## Co jest nie tak

Zdanie przypisuje dostępności 99,99% przestój około 5 minut w roku. Taki rząd wielkości ma sąsiedni próg, 99,999%. Przy 99,99% dopuszczalny przestój jest około dziesięć razy dłuższy: około 52,6 minuty, nie około 5 minut.

Liczba „5 minut” nie jest wzięta znikąd. Po zaokrągleniu tak wygląda wynik dla pięciu dziewiątek. Błąd polega na podstawieniu jej pod cztery dziewiątki.

## Jak to sprawdziłem (źródło)

Źródłem jest rachunek, który da się powtórzyć na kalkulatorze, oraz publiczna tabela dostępności, w której te same rzędy wielkości stoją obok siebie.

Rok średni, z uwzględnieniem lat przestępnych, ma 365,25 dnia.

1. Godziny w roku: 365,25 × 24 = 8 766.
2. Minuty w roku: 8 766 × 60 = 525 960.
3. Ułamek przestoju przy 99,99%: 100% − 99,99% = 0,01% = 0,0001.
4. Przestój: 525 960 × 0,0001 = 52,596 minuty, czyli około 52,6 minuty (52 minuty i około 36 sekund).

W jednym wyrażeniu, tak jak na kalkulatorze z kropką w liczbach:

```text
365.25 * 24 * 60 * 0.0001 = 52.596
```

Liczba „około 5 minut” wychodzi przy progu 99,999%, gdzie ułamek przestoju jest dziesięć razy mniejszy (0,00001):

```text
365.25 * 24 * 60 * 0.00001 = 5.2596
```

To około 5,26 minuty w roku. Hasło „około 5 minut” pasuje do tego wiersza, nie do 99,99%.

Ta sama para liczb jest w tabeli dostępności Google SRE (Appendix A, *Availability Table*): 99,99% daje 52,6 minuty rocznie, a 99,999% daje 5,26 minuty rocznie. Tabela podaje okno niedostępności przy założeniu, że nie ma osobno liczonego planowanego przestoju.

Źródło tabeli: <https://sre.google/sre-book/availability-table/>

Rachunek z roku o długości 365 dni (bez ćwiartki na lata przestępne) daje 52,56 minuty:

```text
365 * 24 * 60 * 0.0001 = 52.56
```

To nadal około 52,6 minuty, nie około 5. Wniosek nie zależy od tego, czy rok liczy się jako 365, czy jako 365,25 dnia.

Tabela Google podaje 52,6 minuty i 5,26 minuty. Nie przypisuję jej wzoru 365,25, którego strona nie rozpisuje. Wzór powyżej sam daje te wartości po zwykłym zaokrągleniu (52,596 → 52,6; 5,2596 → 5,26).

## Poprawna odpowiedź

Dostępność 99,99% oznacza około **52,6 minuty** przestoju w roku, nie około 5 minut.

Krótko: w roku jest 525 960 minut, a przestój to jedna dziesięciotysięczna roku, więc 525 960 × 0,0001 = 52,596 minuty.

## Lekcja / jak unikać

Zanim przyjmiesz okrągłą liczbę przy „dziewiątkach” dostępności:

1. Zapisz ułamek przestoju osobno: 100% minus podany procent.
2. Pomnóż go przez minuty w roku. Jedna dziewiątka więcej zmniejsza przestój dziesięciokrotnie.
3. Sprawdź, czy odpowiedź nie jest wierszem obok (99,99% i 99,999% łatwo zamienić miejscami).
4. Poproś o rachunek krok po kroku i przelicz mnożenie poza oknem czatu, na kalkulatorze.

Pewny ton i równe „około 5 minut” nie zastępują tego mnożenia.
