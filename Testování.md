## Testování
Pro otestování návrhu je připraveno několik fází:

### 1. Testování blokového návrhu
Pro otestování základních bloků návrhu jsou připravené test banch. Ty se nacházejí v adresáři: `RISC-V.srcs/sim_1/new`. Testy využívají kombinace příkazů `assert` a `report` pro vypisování hlášení v případě že nějaký z testovacích příkladů selhal. Po provedení všech testů se do konzole vypíše hláška *Done* do Tcl Console.

- tb_ALU_control
Tento test slouží pro ověření zda fungují jednotlivé funkce na ALU. Při selhání operace vypíše o který test šlo.
- 

### 2. Testovací programy v simulaci
TODO: 

### 3. Spuštění demonstračního programu na desce

#### 0. Nahrání programu na SD kartu
1. Zformátujte SD kartu na formát *fat32*.
	- Můžete použít nástroj: [SD Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/).
2. Připravte si program.
	- Lze použít buď některý z programů v adresáři: *progams*.
	- Nebo můžete napsat vlastní program (dále v sekci Otestování vlastního programu před spuštěním).
3. Přeložte program.
	1. K překladu lze využít například online překladač z  [[6. semestr/PDO-Psani_technicke_dokumentace/README#Překlad zdrojových kódů|Překlad zdrojových kódů]].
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