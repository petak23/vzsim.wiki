|id|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |ts |sl|odk|
|--|----|--|----|----|----|----|----|----|----|----|-----|---|--|---|
|01|UB  |xs|    |c   |    |    |    |dl  |pp  |vú  |     |   |  |odk|
|03|KB  |xs|pts |c   |    |czb |pr_v|dl  |pp  |vú  |sts  |cts|  |odk|
|02|MB  |xs|pts |c   |    |    |    |dl  |pp  |vú  |zast.|cts|  |odk|

### **UB** - 01

nerozvetvený úsek v stanici, na ktorom nekončí žiadna cesta.

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy: ak je väzba tak je tam reťazec: xs1|xs2|xs3|... xs1,xs2... súradnice odkazov

### **KB** - 03

nerozvetvený úsek v stanici, na ktorom končí vlaková alebo posunová cesta v stanici.

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy: ak je väzba tak je tam reťazec: xs1|xs2|xs3|... xs1,xs2... súradnice odkazov
- **c[2]** (_czb_) – poloha ZB
- **y** (_pts_) – por. číslo bitu v LI v TS{c[3]} vždy = 1
- **c[1]** ~~(_cts_) – číslo TS, ktoré sa viaže k tomuto úseku~~
- **sm** (_sts_) – smer platnosti KB, ak 0 tak len pos. cesty
- **ts** (_cts_) – číslo TS, ktoré sa viaže k tomuto úseku

### **MB** - 02

nerozvetvený úsek v medzistaničnom úseku

- **c[0]** (_c_) – cesta-3x4bity
- **dl** – dĺžka úseku
- **n[0]** (_pp_) – príznak priecestia ( číslo PZZ – je pribl. úsek)
- **n[1]** (_vú_) – vmax úseku.
- **odk** – väzba na odkazy: ak je väzba tak je tam reťazec: xs1|xs2|xs3|... xs1,xs2... súradnice odkazov
- **y** (_pts_) – por. číslo bitu v LI v TS{c[3]}
- **c[1]** ~~(_cts_) – číslo TS, ktoré sa viaže k tomuto úseku~~
- **sm** (_zast_) – ak zast tak horné 4 bity smer
- **ts** (_cts_) – číslo TS, ktoré sa viaže k tomuto úseku