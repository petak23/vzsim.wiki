|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|VN  |xs|    |c1  |c2  |sv  |    |dl  |v2  |v1  |pol  |  |odk|
|VK  |xs|    |c1  |c2  |c3  |c4  |dl  |v2,4|v1,3|pol  |  |odk|

### **VN,VK** – výhybky
- **c[0]...c[3]** (_c1...c4_) – cesty: bit 0-11 3x4 bity cesta podľa num. klávesnice, 12-15 odvratná cesta, 16-28 č. odvratnej výh.
- **c[3]** - (_sv_) - spolupracujúca výhybka jej čs
- **dl** – dĺžka úseku
- **n[0]** (_v1, v1,3_) – rýchlosť pre cestu 1 resp. 3
- **n[0]** (_v2, v2,4_) – rýchlosť pre cestu 2 resp. 4
- **odk** – väzba na odkazy ( ak áno cislo cesty)
- **sm** (_pol_) – poloha výhybky: bit 0,1 cesta 1 al. 2; 2,3 cesta 3 al.4; 4,5 ak=1 záver cesta (1 al.2),(3 al.4)