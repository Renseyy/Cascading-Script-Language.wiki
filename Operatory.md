## Dokumentacja jest w trakcie formatowania

# Operacje Przypisania
### Wszystkie przypisania są rozwiązywane na etapie parsowania a nie lekserowania
_! Podane nazwy funkcji mogą się zmienić_
* ` : `  Przypisanie             Assignment  <all>       <all>           (a:b)
* ` :+ ` Dopisanie                           <container> <all>           (a:+b) => (@push(a,b) | a.push(b))
* ` :- ` Odpisanie                           <container> <all>           (a:-b) => (@remove(a,b) | a.remove(b))
* ` :*- ` Odpisanie Wszystkich               <container> <all>           (a:*-b) => (@removeAll(a,b) | a.removeAll(b))
* ` :* ` Zmultiplikowanie                    <container> <all>           (a:*b) 
* ` :+ ` Dodanie                             <number>
* ` :- ` Odjęcie                             <number>
* ` :* ` Mnożenie                            <number>
* ` :/ ` Dzielenie                           <number>
* ` :% ` Reszta z dzielenia                  <number>                    ( a %: b) => (a: a % b)
* ` :. ` Dopisanie tekstu                                                (a:.b) => (a: a.b)
* ` :# ` Dopisanie kontenera                                             (a:#b) => (a: a#b)

***

# Operacje Arytmetyczne 
### Operacje oznaczone {P} są rozwiązywane na etapie parsowania a nie lekserowania
* ` + `  Dodawanie                       Addition        (a + b) JS,PHP
* ` - `  Odejmowanie                     Subtraction     (a - b) JS,PHP
* ` / | ÷ `  Dzielenie                       Division        (a / b) JS,PHP
* ` * | x | x | · | ⋅ `  Mnożenie         Multiplication  (a * b) JS,PHP             
* ` % `  Reszta z dzielenia całkowitego  Modulus         (a % b) JS,PHP
* ` ++ ` Zwiększenie o jeden (Pre)       Increment       (++a )  PHP     {P}
* ` -- ` Zmniejszenie o jeden (Pre)      Decrement       (--a )  PHP     {P}
* ` ++ ` Zwiększenie o jeden             Increment       (a++ )  JS,PHP  {P}
* ` -- ` Zmniejszenie o jeden            Decrement       (a-- )  JS,PHP  {P}
* ` ** ` Podniesienie do potęgi          Exponentiation  (a**2 ) JS
* ` // ` Pierwiastek                     RootExtraction  (a//2 ) ------

***

# Operacje na tekstach
### Użycie ` + ` jest niejednoznaczne, więc może zwracać nieoczekiwane wartości przy konwertowaniu typów
* ` + | . ` Dopisanie tekstu               Addition | Concatenation       (a+b | a.b)   `"Abc"+"Def" | "Abc"."Def"`

***

# Operacje na kontenerach  
### Użycie ` + ` jest niejednoznaczne, więc może zwracać nieoczekiwane wartości przy konwertowaniu typów
* ` + | # ` Dopisanie treści kontenera     Addition | Join     (a+b | a#b) `[1,2,3]+[4,5,6] | [1,2,3]#[4,5,6]`

***

# Operatory logiczne
### Operatora ` == ` można używać ` = `, gdyż nigdy w programie nie jest on używany jako przypisanie
### Należy pamiętać, że w operatorach tak jak we wszystkich stałych językowych nie liczy się wielkość liter
_Operatory  ` AND | OR | XOR | EOR | ~ | NOT` Są używane także przy operacjach bitowych. Ich interpretacja domyślna jest logiczna, jednak zmienia się na bitową, jeżeli operatory są typu <integer>, bądź jeżeli oznaczymy operatory jako binarne_
* ` && | AND | ∧ `                    Logiczne i                             LogicAnd | And      (a && b | a AND b | a ∧ b )
* ` || | OR | ∨ | v `                 Logiczne lub                           LogicOr | Or        (a || b | a OR b | a ∨ b)    
* ` ⊻ | XOR | EOR | <> | != | ~= `    Logiczne XOR | Logiczna nierówność     Inequality | Xor    (a ⊻ b | a XOR b | a <> b | a != b)
* ` ~ | ! | ¬ | NOT`                  Logiczne zaprzeczenie                  LogicNot | Not       
* ` = | == | ⇔ `                     Logiczna równość                       Equality
* ` === | ≡ `                         Logiczna równość i identyczność typów  Identity
* ` !== | ~== `                       Nie identyczność                       NonIdentity
* ` -> | ⇒ | → | TO `                 Logiczna implikacja                    Implication
* ` > `                               Większy niż                            Greater
* ` < `                               Mniejszy niż                           Less
* ` >= | => | ≥ | ⩾ `                         Większy, bądz równy                    GreaterOrEqual
* ` <= | =< | ≤ | ⩽ `                         Mniejszy, bądz równy                   LessOrEqual

***

# Operatory Bitowe
* ` & | AND ` **[ ByteAnd \| And ]**        Bitowe i  (a & b | a AND b )                                     
* ` | | OR ` **[ ByteOr \| Or ]**       Bitowe lub (a | b | a OR b )                            
* ` XOR | EOR | ^ `  Bitowe XOR                                              Xor
* ` << `             Przesunięcie w lewo                                     LeftShift
* ` >> `             Przesunięcie w prawo                                    RightShift

***

# Operatory strumieni danych
* ` >>> `            Przesłanie strumienia do        StreamFrom
* ` <<< `            Przesłanie strumienia z         StreamTo