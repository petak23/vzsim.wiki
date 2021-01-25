|Kľúč|xs|y   |c0  |c1  |c2  |c3  |dl  |n0  |n1  |sm   |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|--|---|
|UB  |xs|    |c   |    |    |    |dl  |pp  |vú  |     |  |odk|
|MB  |xs|pts |c   |    |cts |    |dl  |pp  |vú  |zast.|  |odk|
|KB  |xs|pts |c   |cts |czb |pr_v|dl  |pp  |vú  |sts  |  |odk|
|UO  |xs|    |c   |    |    |    |    |cs1 |cs2 |po   |  |   | 
|MO  |xs|    |c   |    |    |    |    |cs1 |cs2 |po   |  |   |
|[NH](https://github.com/petak23/vzsim/wiki/Charakterov%C3%A9-k%C4%BE%C3%BA%C4%8De#nh-ne--n%C3%A1vestidlo-hlavn%C3%A9-zria%C4%8Fovacie)  |xs|crc |csn |cpn |czb |ckc |vmax|typ |    |sm   |po|   |
|[NE](https://github.com/petak23/vzsim/wiki/Charakterov%C3%A9-k%C4%BE%C3%BA%C4%8De#nh-ne--n%C3%A1vestidlo-hlavn%C3%A9-zria%C4%8Fovacie)  |xs|crc |csn |cpn |    |ckc |    |    |    |sm   |po|   |
|UP  |xs|    |cs1 |cs2 |    |T1  |dl  |    |vú  |sm   |  |odk|
|MP  |xs|pts |cs1 |cs2 |cts |T1  |dl  |    |vú  |sm   |  |odk|
|MA  |xs|pts |prs |vyst|cts |    |dl  |pp  |vú  |sm+z |  |odk|
|MR  |xs|pts |    |    |cts |    |dl  |pp  |vú  |zast.|  |odk|
|KS  |xs|stav|kk  |csv |csb |pr_v|dl  |no  |vú  |n    |  |odk|
|UU  |xs|    |c   |    |    |    |    |    |    |kn   |  |   |
|VN  |xs|    |c1  |c2  |    |    |dl  |v2  |v1  |pol  |  |odk|
|VK  |xs|    |c1  |c2  |c3  |c4  |dl  |v2,4|v1,3|pol  |  |odk|
|ZB  |xs|    |vl1 |vl2 |vl3 |ca_v|czbp|cs1 |cs2 |smr  |  |   |
|TS  |xs|    |    |    |VT  |pr_v|blok|pAB |vid |sm   |  |   |
|SB  |xs|    |sm1 |sm2 |sm3 |sm4 |    |tmin|pts |sm   |  |   |
|MZ  |xs|pts |cts |    |czb |    |dlfi|typ |csb |sm   |  |   |

### **UB** – nerozvetvený úsek, v stanici na ktorom nekončí žiadna cesta
- c – cesta-3x4bity
- dl – dĺžka úseku
- pp – príznak priecestia ( číslo PZZ – je pribl. úsek)
- vú – vmax úseku.
- odk – väzba na odkazy ( 1 – áno ) ak je väzba na výhybku tak č. cesty daný bit=1

### **MB** – ako UB, ale v medzistaničnom úseku
- pts – por. číslo bitu v LI v TS{c[3]}
- cts – číslo TS, ktoré sa viaže k tomuto úseku
- pp – pp ako UB
- zast – ak zast tak horné 4 bity smer

### **KB** – ako UB, ale končí vl, cesta v stanici
- czb – poloha ZB
- pp – ako UB
- pts,cts – ako MB ale pts=1 vždy
- sts – smer platnosti KB, ak 0 tak len pos. cesty.

### **UO** – grafické pole bez významu
- c – cesta
- cs1 – odkaz v smere 1
- cs2 – odkaz v smere 2
- po – smer primárneho odkazu

### **MO** – ako UO, ale v medzistaničnom úseku

### **UU** – šturec
- c – cesta (len 1 znak – smer na ktorí sa pripája)
- kn – príznak „koncového“ návestidla ( 1 – je )

### **NH, NE** – návestidlo hlavné, zriaďovacie
- csn – odkaz v smere návestidla
- cpn – odkaz proti smeru návestidla
- czb – číslo ZB, pre odchodové číslo staničnej koľaje KS
- ckc – číslo konca cesty
- crc – dĺžka rušenia cesty
- typ – typ cesty
- vmax – max. rýchlosť pre danú vl. cestu. Ak neobmedzená = 255
- sviet – či má dané náv. svietiť pre danú cestu
- sm – smer návestidla `|-r|-r|-r|-r|PV|Pr|s2|s1| ([s2,s1] = 1-> ; 2<- | Pr = 1 Pr, ak 0 PrAB | PV = 1 ak je náv. len pre vlaky | -r - rezerva)` 
- po – použité pri posune

### **MR** – úsek so samostatnou predzvesťou
- cvn – odkaz na vchod. náv.
- dl – dĺžka úseku
- vú – vmax úseku
- pts,cts,pp,zast. – ako MB

### **KS** – staničná koľaj
- n – nástupište (xx – hore, dole dať 1 inak 0 – najn. 2 bity)
- csb – poloha staničnej budovy
- kk – bočné dĺžky (smer 1 - horné 4bity a smer 2 - dolné 4 bity )
- dl – dĺžka koľaje
- no – číslo koľaje
- vú – vmax úseku
- odk – väzba na odkazy ( 1 – áno )
- csv – čis. stanice vlaku, ktorý zastavuje.
- stav – stav vlaku na kolaji 1 - stojí a nemusí, 2 - stojí a má, 3 - pripr. na odchod

### **VN,VK** – výhybky
- c1 – 4 – cesty bit 0-11 3x4bity cesta, 12-15 odvr. cesta, 16-28 č. odvratnej výh.
- dl – dĺžka úseku
- v1, v1,3 – rýchlosť pre cestu 1 resp. 3
- v2, v2,4 – rýchlosť pre cestu 2 resp. 4
- odk – väzba na odkazy ( ak áno cislo cesty)
- pol – poloha výhybky bit 0,1 cesta 1 al. 2; 2,3 cesta 3 al.4; 4,5 ak=1 záver cesta (1 al.2),(3 al.4)

### **TS** – traťový súhlas
- VT – voľnosť trate
- sm – primárny smer
- vid – viditeľnosť (1 – vidno /možná zmena ; 0 – nevidno) 
- pAB – príznak AB – TZZ je autoblok – číslo NH v ľub. smere
- blok – blokovaný TS ak 1
- pr_v – ak blok=1 pre aký vlak

### **SB** – staničná budova
- sm – smer 1-|b| ; 2-|B|
- pts – poloha textu názvu stanice
- tmin – min. čas státia – koef pre státie v des. sekúnd
- sm1-4 – smery pre začiatok bit 0-11 smer; 16-27 č. koľ; 12,13 poč stĺpcov max 3; 15±riadok;14±stĺpec(1=+)

### **MZ** – miesto zjavenia / odchodu
- czb – poloha ZB
- csb – poloha textu názvu MZ
- pts,cts – ako MB
- dlfi – fiktívna dĺžka
- typ – typ	-  0 – in/out  1 – in  2 – out
- sm – smer – Platí pre typ 1 a 2

### **ZB** – zadávacia bunka
- cs1 – odkaz v smere 1
- cs2 – odkaz v smere 2
- smr – smer 0-|b---| ; 1-|b---| bit 0; bit 1,2 – počet riadkov-1 
- vl1-vl3 – vlaky vo výpise
- ca_v – dotaz na nový vlak
- czbp – pôvodná ZB

### **UP** – priecestie v stanici
- cs1,cs2 – približovací úsek v smere 1,2
- sm – sused bit 0 sused –xmax; 1 sused +xmax; 3 otv./uzav  PZS; 4 otv./uzav sused PZS
- T1 – predzváňací čas
- dl – dĺžka
- vú – vmax úseku
- odk – väzba na odkazy

### **MP** – ako UP ale na trati
- pts, cts – ako MB

### **MA** – priest. oddiel AB
- pts, cts, dl, vú, pp – ako MR
- vyst – výstraha ak zakl. stav tak = 1, trvalo = 100, inak = 0
- prs – primárna strana pri 2 koľajke
- sm –  b. 0,1 smer AB – 1,2; b.2 –0 je vidno, b.4-7 zast. ako MB