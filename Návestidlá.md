|id|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |sl|odk|
|--|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|06|NH  |xs|crc |csn |cpn |czb |ckc |vmax|typ |    |sm   |po|   |
|08|NE  |xs|crc |csn |cpn |    |ckc |    |    |    |sm   |po|   |

### NH - 06, NE - 08 – návestidlo hlavné, zriaďovacie
- **c[0]** (_csn_) – odkaz v smere návestidla
- **c[1]** (_cpn_) – odkaz proti smeru návestidla
- **c[2]** (_czb_) – číslo ZB, pre odchodové číslo staničnej koľaje KS
- **c[3]** (_ckc_) – číslo konca cesty
- **y** (_crc_) – dĺžka rušenia cesty
- **n[0]** (_typ_) – typ cesty
- **dl** (_vmax_) – max. rýchlosť pre danú vl. cestu. Ak neobmedzená = 255
- **sm** – smer návestidla `|-r|-r|-r|-r|PV|Pr|s2|s1| ([s2,s1] = 1-> ; 2<- | Pr = 1 Pr, ak 0 PrAB | PV = 1 ak je náv. len pre vlaky | -r - rezerva)` 
- **sl** (_po_) – použité pri posune