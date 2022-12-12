# Zmienne w CSL
## Deklarowanie i definiowanie
Zmiennych w CLS nie trzeba deklarować, deklarują się one automatycznie ze swoim pierwszym pojawieniem się (wykrywane to jest to na etapie parsowania). Można to jednak wykonać jeżeli chcemy narzucić typ zmiennej, co pozwoli nam na etapie transpilacji wykryć możliwe błędy automatycznego rzutowania typów. Przy okazji można funkcje od razu zdefiniować
### Przykłady:
Deklaracja zmiennej bez typu: `$var`

Deklaracja z typem: `<string> $text`

Wiele zmiennych tekstowych: `<string> $text, $text2`

Wiele zmiennych w tym druga bez typu jawnego: `<string> $text $anotherVar` jednoznacznie z `<string> $text; $anotherVar`

## Podstawowe typy:
* `<string>`, `<str>` - tekst
* `<number>`, `<num>` - liczba
  * `<dimension>`, `<dim>` - liczba z jednostką
  * `<integer>`, `<int>` - liczba całkowita
  * `<integerDimension>`, `<intDim>` - całkowita liczba z jednostką
  * `<percentage>`, `<per>` - procent
* `<container>`, `<con>` - kontener danych
  * `<node>` - Węzeł w drzewie dom
  * `<array>`, `<arr>` - tablica
    * `<set>` - zbiór elementów, nie powtarzających się
  * `<table>`, `<tab>` - tabela, key => value
* `<function>`, `<fun>` - fragment kodu posiadający kontekst deklaracji i kontekst wykonania
  * `<callable>` - fragment kodu wraz z kontekstem wykonania
* `<color>`, `<col>` - kolor
* `<inline>` - reprezentuje node będący jednowymiarowy
* `<block>` - reprezentuje wielowymiarowy node
* `<bool>` - zmienna typu logicznego

## Zaawnsowane typy
* <?string>

