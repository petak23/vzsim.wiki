|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|UB  |xs|    |c   |    |    |    |dl  |pp  |vú  |     |  |odk|
|KB  |xs|pts |c   |cts |czb |pr_v|dl  |pp  |vú  |sts  |  |odk|
|MB  |xs|pts |c   |cts |    |    |dl  |pp  |vú  |zast.|  |odk|

### **UB** 

nerozvetvený úsek v stanici, na ktorom nekončí žiadna cesta.

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy ( 1 – áno ) ak je väzba na výhybku tak č. cesty daný bit=1

### **KB** 

nerozvetvený úsek v stanici, na ktorom končí vlaková alebo posunová cesta v stanici.

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy ( 1 – áno ) ak je väzba na výhybku tak č. cesty daný bit=1
- **c[2]** (_czb_) – poloha ZB
- **y** (_pts_) – por. číslo bitu v LI v TS{c[3]} vždy = 1
- **c[1]** (_cts_) – číslo TS, ktoré sa viaže k tomuto úseku
- **sm** (_sts_) – smer platnosti KB, ak 0 tak len pos. cesty.

### **MB** 

nerozvetvený úsek v medzistaničnom úseku

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy ( 1 – áno ) ak je väzba na výhybku tak č. cesty daný bit=1
- **y** (_pts_) – por. číslo bitu v LI v TS{c[3]}
- **c[1]** (_cts_) – číslo TS, ktoré sa viaže k tomuto úseku
- **sm** (_zast_) – ak zast tak horné 4 bity smer