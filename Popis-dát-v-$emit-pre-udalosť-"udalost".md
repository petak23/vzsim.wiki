### `this.$emit('udalost', data )`

### data:
|kde                          |int|int|Object|int|array|string        |
|-----------------------------|---|---|------|---|-----|--------------|
|selectMenu pre RC            |cas| xs|      |nst|     |do:'rusCestu' |
|postavCestu zmena TS         |cas| xs|cesta |   |     |do:'zmenTS'   |
|postavCestu prestav VN       |cas|   |cesta |nst|prvky|do:'prestavVN'|
|postavCestu zmena stav prvoku|cas| xs|      |nst|     |do:'zmenPrvok'|

### Štruktúra poľa prvky:     
pri vstupe do časovača:     
`{cas, xs, sm}`    
pri návrate z časovača inak:     
`{cas, xs, cesta, sm, do:'prestavVN'}`      
xs môže byť int|Array