|Kľúč|xs|y   |c0  |c1  |c2  |c3  |dl  |n0  |n1  |sm   |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|NH  |xs|crc |csn |cpn |czb |ckc |vmax|typ |    |sm   |po|   |
|NE  |xs|crc |csn |cpn |    |ckc |    |    |    |sm   |po|   |

### **NH, NE** – návestidlo hlavné, zriaďovacie
- csn – odkaz v smere návestidla
- cpn – odkaz proti smeru návestidla
- czb – číslo ZB, pre odchodové číslo staničnej koľaje KS
- ckc – číslo konca cesty
- crc – dĺžka rušenia cesty
- typ – typ cesty
- vmax – max. rýchlosť pre danú vl. cestu. Ak neobmedzená = 255
- sviet – či má dané náv. svietiť pre danú cestu
- sm – smer návestidla `|-r|-r|-r|-r|PV|Pr|s2|s1| ([s2,s1] = 1-> ; 2<- | Pr = 1 Pr, ak 0 PrAB | PV = 1 ak je náv. len pre vlaky | -r - rezerva)` 
- po – použité pri posune