# Nawiasy kwadratowe
## Funkcje i rozróżnianie między nimi
### Zasięg logiczny - (Logic:scheme<function>)
- `[<((<attribute> <compare> <string>)+)|<regex>>]` - testuje podane atrybuty pod względem wystąpienia funkcji, działa dokładnie tak samo jak [CSS attribute selector](https://www.w3schools.com/css/css_attribute_selectors.asp). Dostępna jest też funkcja z pełnymi regexami zamiast stringa. O takim zapinie można poczytać więcej na -> stronie regexów 
- **[Rozpoznajemy to po regexie, bądź znakach przyrównania]** 
- _Warto zauważyć, ze gdy damy sam atrybut, to zostanie to potraktowane jako indeks, co jednak zadziała tak samo, bo zwróci nam ten element jeżeli istnieje_
### Określenie zakres liczb - (Range:start, end)
- `[<?int>:<?int>]` np `[0:4]` (od zera do czterech), `[-1:-4]` (przydatne przy tablicach -> dokumentacja tablic, `[0:]` (Od początku do INF,przydatne przy tablicach), `[:10]` - (od N_INF do 10) 
- **[Przypisywane gdy w tekście zostanie znalezione `:`]**
### Określenie zaawansowanej funkcji zasięgu (SchemeRange:function)
- `[< scheme<function> | <function (<uint>)>>]` działa zasadniczo jak nth-child() opisane tu: [MDN: nth-child](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child) w przypadku funkcji przyjmuje ona jeden argument który jest typu unsigned int 
- **[rozpoznajemy gdy zostanie przekazana funkcja lub schemat] **
### Pobranie indeksu contenera - (getIndex:name)
 - `[<string>]` np `[0]`, `[width]`, `['width']` 
 - **Gdy żadna z wyższych opcji nie została przyjęta**