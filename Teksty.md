# Teksty proste
Oznaczamy poprzez ` ' ` mogą one mieć wiele lini, możemy w nich umieszczać wszystkie znaki, natomiast znaki specjalne (` ' ` ` \ `) trzeba poprzedzić ` \ ` 
Przykład: 
``` CSL
$Text: 'To jest mój
wieloliniowy
tekst prosty'
```

# Teksty zaawansowane
Oznaczamy poprzez ` " ` lub ' \` ' mogą one mieć wiele lini, możemy w nich umieszczać wszystkie znaki. Można w nich zamieszczać fragmenty, które zostaną przetworzone, i zwrócona przez nich wartość zostanie przypisana w danym miejscu
Przykład: 
``` CSL
$Text: `To jest mój
wieloliniowy
tekst zaawansowany ze zmienną {$zmienna} w środku`

$Text2: " Można używać instrukcji warunkowych:
{ @if($można){
   return "Można"
  }

}
```

# Łączenie tekstu
Teksty można łączyć ze sobą operatorem ` + ` (niejednoznaczny) bądź ` . ` (jednoznaczny)
Przykład:
```
"Ala ".'ma '+`kota` = 'Ala ma kota'
```