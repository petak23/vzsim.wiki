|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|VN  |xs|    |c1  |c2  |sv  |    |dl  |v2  |v1  |pol  |  |odk|

### **VN** – výhybky
- **c[0], c[1]** (_c1, c2_) – cesty: bit 0-11 3x4 bity cesta podľa num. klávesnice
- **c[2]** - (_sv_) - spolupracujúca výhybka jej xs
- **dl** – dĺžka úseku
- **n[1]** (_v1_) – rýchlosť pre cestu 1
- **n[0]** (_v2_) – rýchlosť pre cestu 2
- **odk** – väzba na odkazy. Ak áno bit 0 = 1 pre cestu 1; bit 1 = 1 pre cestu 2. Ak pre obe tak obe = 1.
- **sm** (_pol_) – poloha výhybky: bit 0,1 cesta 1 al. 2; bit 4 = 1 záver cesty