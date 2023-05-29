# Testování
Pro otestování návrhu je připraveno několik fází:

## 1. Testování blokového návrhu
Pro otestování základních bloků návrhu jsou připravené test banch. Ty se nacházejí v adresáři: `RISC-V.srcs/sim_1/new`. Testy využívají kombinace příkazů `assert` a `report` pro vypisování hlášení v případě že nějaký z testovacích příkladů selhal. Po provedení všech testů se do konzole vypíše hláška *Done* do Tcl Console.

### tb_ALU_control.vhd
Test `tb_ALU_control.vhd` slouží pro ověření zda fungují jednotlivé funkce na ALU. Při selhání operace vypíše o který test šlo. V simulaci se testují operace sčítání, odčítání, bitový posun, rotace, porovnání a  operace booleovské algebry.
![ALU_simulation](./assets/ALU_simulation.PNG)

### tb_PC_control.vhd
Simulace čítače instrukcí se nachází v souboru `tb_PC_control.vhd`. Povšimněte si v simulaci jak je signál `branch` nastavován do jedničky v případech, kdy se má skákat v programu.
![PC_simulation](./assets/PC_simulation.PNG)

### tb_memory_control.vhd
Simulace `tb_memory_control.vhd` ověřuje čtení a zápis do paměti. Kontroluje zda nezarovnaný přístup vyvolává výjimku. Proto si můžete všimnout, že se v simulaci několikrát aktivuje signál `reset_all`, který resetuje celý procesor včetně hlášení o výjimkách. 
![MEM_simulation](./assets/MEM_simulation.PNG)

## 2. Testovací programy v simulaci
Pro základní otestování funkčnosti návrhu bylo vytvořeno několik různých programů. Testy se spouštějí pomocí stejného souboru simulace, pro nahrání jiného programu je potřeba postupovat podle návodu [jak nahrát programu do simulace](./Nahrání_jiného_programu_do_simulace).

### Test aritmetiky
Pro základní test aritmetiky byl zvolen program výpočtu sumy. Vzniklo několik jeho variant. První varianta testuje pouze základní aritmetické operace a cyklus for. Druhá varianta testuje i volání funkce.

![Program_sum(10)](./assets/Program_sum(10).PNG)

V simulaci je spuštěn program sečti posloupnost čísel od $1$ do $10$.
Všimněte si že výsledek je v signálu `ALU_result` má hodnotu $55$.

### Test paměti
Program testující práci s pamětí, které bude později využita při ukládání proměnných na zásobník a jejich čtení, nebo při komunikaci se zařízeními mapovanými do paměti. Cyklus for postupně ukládá do paměti data, následně je čte a ověřuje zda jsou shodná. Začne na čísle 0 a postupně inkrementuje až do velikosti paměti. S hodnotou proměnné se posouvá i adresa, na kterou se má data uložit. Pokud se někde vyskytne chyba, program se ukončí. Simulace je uvedena na obrázku.
![Program_mem_test](./assets/Program_mem_test.PNG)

### Fibonacci
Algoritmus [Fibonacciho posloupnosti](https://cs.wikipedia.org/wiki/Fibonacciho_posloupnost) byl zvolen protože pro výpočet nepotřebuje operace násobení a dělení. Nejdříve byla využita jeho sekvenční verze, která využívá cyklus for, pro otestování základní funkčnosti. Následně byla využita rekurzivní verze, která využívá zásobník. 

![Vzorec](https://wikimedia.org/api/rest_v1/media/math/render/svg/675bed5fe321790188f33216cfe2f97c39a04633)

![[./assets/Program_fib(10).PNG]]

Ze simulace je patrné, že po uplynutí času $134\; us$ se procesor dopočítá k hodnotě $fib(10) = 55$, což je očekávaný výsledek.


## 3. Spuštění demonstračního programu na desce

#### 0. Nahrání programu na SD kartu
1. Zformátujte SD kartu na formát *fat32*.
	- Můžete použít nástroj: [SD Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/).
2. Připravte si program.
	- Lze použít buď některý z programů v adresáři: *progams*.
	- Nebo můžete napsat vlastní program (dále v sekci Otestování vlastního programu před spuštěním).
3. Přeložte program.
	1. K překladu lze využít například překladač [online](./Překlad_zdrojových_kódů_pro_RISC-V).
	2. Hexdump uložte do souboru s příponou *.txt*.
1. Vytvořte program ve formátu *.raw*.
	- Použijte program *vivado_datafile_generator.py* pro vygenerování *.raw* souboru.
1. Nahrajte *.raw* soubor na předem připravenou SD kartu.

#### 1. Xilinx Vivado:
1. Otevřít: Wraper projekt
2. Otevřít blokový design
Show ip status
upgrade selected

3. Vygenerujte bitstream
PROGRAM AND DEBUG -> Generate Bitsream
Design runs (průběh)

4. Exportovat bitstream:
File -> export -> hardware
Include bitstream

#### 2. Xilinx Vitis:
Vyberte cestu k adresáři: **RISCvonZED**
Zelený je projekt
Zbuildovat: strl+b (nebo kladívkem)

#### 3. Připojení desky
1. Ve správci zařízení zjistěte jaké zařízení sériové linky vede vývojovou desku. V mém případě šlo o port `COM4`.
2. Spusťte aplikaci pro komunikaci po seriové lince, například `Putty`.
	 - Nastavte port: `COM4`
	 - Rychlost komunikace: `115200`
	 - Případně nastavte logování komunikace.
3. 

**debug** -> **debug**
F5 - step in
F6 - step over
F8 - run until

disconect

tlačítka:
prog - naprogramuj FPG z SD 
rst - reset ARMU

Když zmáčknu oboje, tak se to úspěšně restartuje

F3 - místo implementace kódu

cltr + alt + r - refaktor
ctrl + shift + g - všechny výskyty
ctrl + shift + f - formatovat