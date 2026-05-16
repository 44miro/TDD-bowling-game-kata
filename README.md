# Bowling Game Kata - TDD

Repozytorium zawiera implementację zadania "Bowling Game Kata" w języku Java. Projekt został zrealizowany z rygorystycznym zachowaniem podejścia **Test-Driven Development (TDD)**.

## Główne założenia i funkcjonalności
* Krokowe odtworzenie logiki gry w kręgle z zachowaniem czystej historii commitów (od Gutter Game po Perfect Game).
* Uzupełnienie implementacji klasy `Game` o niestandardowe testy jednostkowe, sprawdzające m.in.:
    * rzucanie wyjątków przy ujemnej liczbie zrzuconych kręgli,
    * walidację rzutów powyżej 10 kręgli w jednej turze,
    * próby wykonania rzutu po poprawnym zakończeniu gry.

## Wykorzystane technologie
* Java
* JUnit 4
* Maven