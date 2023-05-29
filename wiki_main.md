# Technická dokumentace

### Struktura repositáře
```Bash
$ tree -d -L 4
├── assets
├── DOC
│   └── official
├── programs
└── RISC-V
    ├── RISC-V.gen
    │   └── sources_1
    │       └── ip
    ├── RISC-V.ip_user_files
    │   ├── ip
    │   ├── ipstatic
    │   ├── mem_init_files
    │   └── sim_scripts
    ├── RISC-V.runs
    │   └── synth_1
    ├── RISC-V.sim
    │   └── sim_1
    │       └── synth
    └── RISC-V.srcs
        ├── sim_1
        │   └── new
        └── sources_1
            ├── ip
            └── new
```
Obsahuje adresářů:
- `RISC-V/`  - projekt IDE Vivado
- `programs/` - programy pro otestování procesoru a přiložené scripty
- `RISC-V.srcs/sources_1/new` - *.VHD* zdrojové soubory 
- `RISC-V.srcs/sim_1/new` - testovací soubory pro simulace

### Slovníček

| Anglicismus | Český ekvivalent |
| --- | --- |
| kompilace | překlad |
| kompilátor | překladač |
| test banch | testová sestava |


## Seznam zkratek

| zkratka | význam                             |
| ------- | ---------------------------------- |
| IDE     | Integrated Development Environment |
| HW      | Hardware                           |
| GUI     | Graphical User Interface           | 

## Dílčí kapitoly
Práce je rozdělena do několika oddělených sekcí, tak aby umožnovala čtenáři projít jen ta témata, která ho aktuálně zajímají:
- [Krátký průvodce IDE Vivado](./Krátký_průvodce_IDE_Vivado)

Vytváříme vlastní program:
- [Programování v assembly pro RISC-V](./Programování_v_asembly)
- [Otestování vlastního programu před spuštěním](Otestování_programu)
- [[Překlad_zdrojových_kódů_pro_RISC-V]]

## Spuštění simulace
Okno simulace
Scope
Přidání sledovaného signálu
Okno simulace:
- Zoom in
- Zoom out
- Zoom fit
Scrolovaní myší

Ovládání simulace
Debugování
F8

Restartování simulace
Klikněte pravým tlačítkem myši na odrážku:
**SIMULATION** ->**Close simulation**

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

## Nahrání jiného programu
Pro změnu programu v simulaci *tb_run_program.vhd* je potřeba změnit soubro: *program.mem*  přesunout jej do správného adresáře.

### 1. hex dump
Vzorové programy jsou připraveny v souborech *.txt* v adresáři: `RISC-V/programs/`. Pro překlad vlastního kódu lze například použít online překladač.

### 2. Aktualizace .mem souboru
Python script `RISC-V/programs/vivado_datafile_generator.py` slouží pro přepis hex-dump souboru do formátu .coe:
```Bash
$ python3 .\vivado_datafile_generator.py -h    
usage: vivado_datafile_generator.py [-h] -i INPUT
                                    [-o OUTPUT] [-r RADIX]
                                    [-f FORMAT]

Aplication for generating COE and MEM file.

options:
  -h, --help            show this help message and exit   
  -i INPUT, --input INPUT
                        input file
  -o OUTPUT, --output OUTPUT
                        output file
  -r RADIX, --radix RADIX
                        radix
  -f FORMAT, --format FORMAT
                        file format
```
Pro vygenerování nového souboru *.mem* s obsahem paměti ze souboru *sum.txt* zadejte příkaz:
```Bash
python3 vivado_datafile_generator.py -i sum.txt -o program.mem
```

### 3. Nahraní nového programu do simulace
Test banch *tb_run_program.tb* spouští program uložený do souboru: *program.mem*. Pro spuštěné nového programu je potřeba výše vygenerovaný soubor přesunout do adresáře *./RISC-V.srcs/sources_1/new/* a restartovat simulaci.

Nyní již můžete spustit simulaci s novým programem. 




## Zdroje:
- https://stackoverflow.com/questions/74231514/how-to-install-riscv32-unknown-elf-gcc-on-debian-based-linuxes
- https://stackoverflow.com/questions/31390127/how-can-i-compile-c-code-to-get-a-bare-metal-skeleton-of-a-minimal-risc-v-assemb
- https://web.eecs.utk.edu/~smarz1/courses/ece356/notes/assembly/




