Tento článok popisuje jednotlivé prvky, z ktorých sa skladá simulácia.

Niekoľko vysvetliviek na úvod:

### Smer
pre simuláciu sa berie smer nasledovne: **1: ->** | **2: <-**

### Cesta
Ak je spomenutá jedná sa o postupnosť troch čísel podľa numerickej klávesnice.

|č1|č2|č3|
|--|--|--|
| 7| 8| 9|
| 4| 5| 6|
| 1| 2| 3|

Napríklad cesta 459 bude graficky vyzerať: ![cesta 459](http://vzsim.echo-msz.eu/images/Cesta459-priklad.png)

> POZOR!!! Cesta musí byť zadaná pre smer z ľava do prava a teda **459** nie ~~954~~

Špeciálna cesta je cesta 852 alebo 258 táto sa zadáva podľa naväzujúcich prvkov.

Prípad použitia cesty **258**:  ![cesta 258](http://vzsim.echo-msz.eu/images/Cesta258-priklad.png)  Prípad použitia cesty **852**:  ![cesta 852](http://vzsim.echo-msz.eu/images/Cesta852-priklad.png)

### Tabuľka prvkov

|Kľúč|xs|y   |c[0]|c[1]|c[2]|c[3]|dl  |n[0]|n[1]|sm   |ts |sl|odk|
|----|--|----|----|----|----|----|----|----|----|-----|---|--|---|
|[UB](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)  |xs|    |c   |    |    |    |dl  |pp  |vú  |     |   |  |odk|
|[MB](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)  |xs|pts |c   |~~cts~~ |    |    |dl  |pp  |vú  |zast.|cts|  |odk|
|[KB](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)  |xs|pts |c   |~~cts~~ |czb |pr_v|dl  |pp  |vú  |sts  |cts|  |odk|
|UO  |xs|    |c   |    |    |    |    |cs1 |cs2 |po   |   |  |   | 
|MO  |xs|    |c   |    |    |    |    |cs1 |cs2 |po   |   |  |   |
|[NH](https://github.com/petak23/vzsim/wiki/N%C3%A1vestidl%C3%A1)  |xs|crc |csn |cpn |czb |ckc |vmax|typ |    |sm   |   |po|   |
|[NE](https://github.com/petak23/vzsim/wiki/N%C3%A1vestidl%C3%A1)  |xs|crc |csn |cpn |    |ckc |    |    |    |sm   |   |po|   |
|UP  |xs|    |cs1 |cs2 |    |T1  |dl  |    |vú  |sm   |   |  |odk|
|MP  |xs|pts |cs1 |cs2 |~~cts~~ |T1  |dl  |    |vú  |sm   |cts|  |odk|
|MA  |xs|pts |prs |vyst|~~cts~~ |    |dl  |pp  |vú  |sm+z |cts|  |odk|
|MR  |xs|pts |    |    |~~cts~~ |    |dl  |pp  |vú  |zast.|cts|  |odk|
|[KS](https://github.com/petak23/vzsim/wiki/Stani%C4%8Dn%C3%A1-ko%C4%BEaj)  |xs|stav|kk  |csv |csb |pr_v|dl  |no  |vú  |n    |   |  |odk|
|UU  |xs|    |c   |    |    |    |    |    |    |kn   |   |  |   |
|[VN](https://github.com/petak23/vzsim/wiki/V%C3%BDhybky)  |xs|    |c1  |c2  |sv  |    |dl  |v2  |v1  |pol  |   |  |odk|
|ZB  |xs|    |vl1 |vl2 |vl3 |ca_v|czbp|cs1 |cs2 |smr  |   |  |   |
|TS  |xs|    |    |    |VT  |pr_v|blok|pAB |vid |sm   |   |  |   |
|SB  |xs|    |sm1 |sm2 |sm3 |sm4 |    |tmin|pts |sm   |   |  |   |
|MZ  |xs|pts |~~cts~~ |    |czb |    |dlfi|typ |csb |sm   |cts|  |   |

### [**UB** – nerozvetvený úsek v stanici, na ktorom nekončí žiadna cesta](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)

### [**KB** – nerozvetvený úsek v stanici, na ktorom končí vlaková alebo posunová cesta v stanici](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)

### [**MB** – nerozvetvený úsek v medzistaničnom úseku](https://github.com/petak23/vzsim/wiki/%C3%9Aseky)

### **UO** – grafické pole bez významu
- c – cesta
- cs1 – odkaz v smere 1
- cs2 – odkaz v smere 2
- po – smer primárneho odkazu

### **MO** – ako UO, ale v medzistaničnom úseku

### **UU** – šturec
- c – cesta (len 1 znak – smer na ktorí sa pripája)
- kn – príznak „koncového“ návestidla ( 1 – je )

### [**NH, NE** – návestidlo hlavné, zriaďovacie](https://github.com/petak23/vzsim/wiki/N%C3%A1vestidl%C3%A1)

### **MR** – úsek so samostatnou predzvesťou
- cvn – odkaz na vchod. náv.
- dl – dĺžka úseku
- vú – vmax úseku
- pts,cts,pp,zast. – ako MB

### [**KS** – staničná koľaj](https://github.com/petak23/vzsim/wiki/Stani%C4%8Dn%C3%A1-ko%C4%BEaj)

### [**VN** – výhybky](https://github.com/petak23/vzsim/wiki/V%C3%BDhybky)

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