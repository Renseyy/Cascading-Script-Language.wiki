# Czym są konteksty leksowania?
Konteksty leksowania pozwalają lekserowi na rozróżnienie znaczenia różnych znaków w zależności od miejsca w którym się znajdują. Przykładowo, w kontekście logicznym `AND` oznacza logiczne `i` natomiast w kontekście przypisania, oznacza `bitowego i`.

Dzięki takiemu podejściu, możemy wyeliminować dużo błędów, ale co ważniejsze rozbudować funkcjonalność w oparciu o zasady logiki i kompatybilności z CSS'em. W przypadku definiowania specjalnych słów kluczowych jest możliwość określenia kontekstu w którym należy je interpretować. Dzięki temu może istnieć jednocześnie typ `red` ale też `red` określa także kolor czerwony

# Konteksty 
## Kontekst Fragmentu [context: fragment]
**Kontekst Fragmentu** to podstawowy kontekst w CSL. Wyróżnia wszelkie rzeczy nieznajdujące się w żadnym innym kontekście. Rozpoczyna go znak `{` a kończy `}`. Jest także domyślnym przy wczytywaniu pliku. Możemy w nim wykonywać `linie` kończące się znakiem `\n` bądź `;`. Można je zagnierzdżać _W tym kontekście spacje mają znaczenie_
- Przykład: 
```
body{
 @witam
}
```

## Kontekst Przypisania [context: assignment]
**Kontekst Przypisania** zbiera operacje które należy wykonać na czymś. Rozpoczyna się zawsze przez `:` ale występuje jedynie w kontekście fragmentu Kończy go znak `\n` bądź `;`. Używa symboli matematycznych do określania operacji na zmiennych, tablicach bądź funkcjach, może być także używany do przekazania argumentu do funkcji. Nie można go zagnieżdzać

- Przykład: 
```
:"siema"
```
## Kontekst grupowania[context: group]
**Kontekst Grupowania** Rozpoczyna się `(` a kończy `)` Pozwala grupować argumenty, ale także wykonywać operacje matematyczne. można w nim oddzielać argumenty `,` i tworzyć podgrupy z wykorzystaniem `:` i `;`.Można je zagnieżdzać. _W tym kontekście spacje mają znaczenie_

- Przykład: 
```
(:1,2,3;:1,2,3;)
(1 2 3 / 1 2 3)
(2+2) 
(2/2) // Tutaj dzielimy 2/2
(2 / 2) //Tutaj przekazujemy dwa argumenty, wewnątrz funkcji calc jest to przetwarzane na dzielenie
```
## Kontekst logiczny[context: logic]
**Kontekst Logiczny** Pozwala przekazywać agrumenty jako sprawdzającą funkcję logiczną

- Przykład: 
```
[siema] //Prawdziwy element o takim indexie
[width = 10px] //Prawdziwe wszystko co ma width = 10px
[%:2n+1;]
```
## Kontekst Atrybutu[context: attribute]
**Kontekst Atrybutu** Pozwala dodawać do wszystkich objektów dodatke dane. Rozpoczyna się znakami `#[` a kończy `]`
- Przykład: 
```
#[Route(/path)] ustawia atrybu route na warotść /path
#[Light{
 source: &lightSource 
 force: 10
}] ustawia atrybut Light na taki contener
```
## Kontekst Atrybutu[context: attribute]
**Kontekst Atrybutu** Pozwala dodawać do wszystkich objektów dodatke dane. Rozpoczyna się znakami `#[` a kończy `]`
- Przykład: 
```
#[Route(/path)] ustawia atrybu route na warotść /path
#[Light{
 source: &lightSource 
 force: 10
}] //ustawia atrybut Light na taki contener
```
## Kontekst typu[context: type]
**Kontekst typu** Pozwala dodawać wymusznie typu do wszystkich objektów. Rozpoczyna się znakami `<` a kończy `>` nie może występować w typie logicznym, gdyż tam typ to zawsze `boolable`
- Przykład: 
```
<int>
<string>
```