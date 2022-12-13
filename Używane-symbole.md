# `+` - Addition
* [ L ] Oznaczenie, że liczba jest dodatania; plus znajduje się bez przerwy przed liczbą | +123, +12.9px
* [ P ] Wybiera element ustawiony dosłownie za drugim elementem; Oba obiekty są typu <node> lub pochodnego | .witom + (<node> $serdecznie)
* [ P ] Dołącza element do kontenera z lewej strony; Z lewej strony znajduje się znak przypisania i contener [funkcja `_push()`] | $test: +"siema" + 123 +(23)
* [ P ] Wywołanie na typie z lewej strony ( albo na najbliższym wspólnym typie, jeżeli istnieje ) funkcji `_add()`; 

# `-` - Subtraction
* [ L ] Oznaczenie, że liczba jest ujemna; minus znajduje się bez przerwy przed liczbą | -123, -12.9px
* [ P ] Odłącza wszystkie elementy do kontenera z lewej strony; Z lewej strony znajduje się znak przypisania i contener | $test: -"siema" - 123 -(23)
* [ P ] Wywołanie na typie z lewej strony funkcji `_subtract()`;

# `÷` - MathDivision
* [ L ] Wywołuje funkcje `_divide()`

# `/` - Division
* [ L ] `//` pozwala nam wykonac działanie dzielenia zapisywane jako `RootExtraction` wywołuje funkcje `_extractRoot()`
* [ P ] Jeżeli znajduje się w ramach kontenera typu `<spacedArray>` to nic nie robi (zachowanie kompatybilności z css'em)
* [ P ] Wywołuje funkcje `_divide()`

# ` x | x | · | ⋅ ` - MathMultiplication
* [ L ] Wywołuje funkcje `_multiply()`

# ` * ` - Multiplication
* [ L ] `**` pozwala nam wykonac działanie dzielenia zapisywane jako `Exponentiation` wywołuje funkcje `_raiseToPower()`
* [ P ] Wywołuje funkcje `_multiply()`

# ` # ` - Hash sign
* [ L ] `**` pozwala nam wykonac działanie dzielenia zapisywane jako `Exponentiation` wywołuje funkcje `_raiseToPower()`
* [ P ] Wywołuje funkcje `_multiply()`