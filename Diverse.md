[Om oversættelse af tilføjelser](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Internationalization)

**Genbrug af variabler i en streng**  
Det kan godt lade sig gøre at bruge samme variabel flere gange i den samme streng, fx "Du bør overveje at blokere sporing fra %1$S på dette websted, hvis du ikke genkender eller stoler på %1$S."

**Dato-variabler**  
I variabler med syntaks som `{ DATETIME($date, month: "long", year: "numeric") }` har det ingen effekt at bytte rundt på month/year/etc. Output vil altid følge konventionerne defineret af [CLDR](https://www.unicode.org/cldr/charts/47/summary/da.html#5d6ea98708b9b43b)
