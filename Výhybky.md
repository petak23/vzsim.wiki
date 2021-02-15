|id|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |sl|odk|
|--|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|16|VN  |xs|    |c1  |c2  |sv  |    |dl  |v2  |v1  |pol  |  |odk|

### VN - 16 – výhybky
- **c[0], c[1]** (_c1, c2_) – cesty: bit 0-11 3x4 bity cesta podľa num. klávesnice
- **c[2]** - (_sv_) - spolupracujúca výhybka jej xs
- **dl** – dĺžka úseku
- **n[1]** (_v1_) – rýchlosť pre cestu 1
- **n[0]** (_v2_) – rýchlosť pre cestu 2
- **odk** – väzba na odkazy. Max. príklad: `xs1|xs2|...|a|xs3|xs4|...|b|xs5|xs6|...` Kde `xs1` a `xs2` odkazy pre spoločnú časť výhybky; `a` - označenie prvej vetvy a `xs3` a `xs4` odkazy pre túto prvú vetvu; `b` - označenie druhej vetvy a `xs5` a `xs6` odkazy pre túto druhú vetvu.
- **sm** (_pol_) – poloha výhybky: bit 0,1 cesta 1 al. 2; bit 4 = 1 záver cesty