# Základní pojmy z IDE Vivado

### Ikony ovládání okna
![ikony okna](./assets/window_buttons.PNG)
Funkce ikon:
- **Help** - otevře okno nápovědy,
- **Minimize** - minimalizuje dané okno a připne jej na levou svislou lištu,
- **Maximize** - zvětší okno na úrovni editoru,
- **Float** - odpojí okno z editoru a umožní jeho volné umístění,
- **Close** - okno nadobro zavře.

### Sources
Okno sources zobrazuje přehled projektu jako strukturu adresářů. Základní dělení je na:
- **Design Sources**, zde jsou umístěny všechny ".vhd" soubory s definicí návrhu.
- **Constrains**
- **Simulation Sources**, zde jsou soubory *test banch* pro simulaci.
- **Utility Sources**

![Sources](./assets/Sources.PNG)

### Vlastnosti souborů
V okně vlastností souborů je možné měnit parametry souboru. Typ slouží k nastavení v jaké revizi jazyka VHDL je soubor napsaný.

![Source_File_Properties](./assets/Source_File_Properties.PNG)

### Flow Navigator
Umožnuje ovládat nástroje jednotlivých fází vývoje. 
- **Elaborated Design**
Generuje návrh z ".vhd" souborů popisujících HW. Před generováním designu je potřeba nejprve zvolit *Top design*, v okně **Source** klikněte pravým na soubor zdrojového kódu návrhu a zvolte **Set as Top**. 
- **Simulation**
Spouští simulaci souborů *test banch*, ten je zapotřebí vybrat jako *Top design*, v okně **Source** klikněte pravým na soubor zdrojového kódu simulace a zvolte **Set as Top**.

![Flow_Navigator](./assets/Flow_Navigator.PNG)

### Tcl Console
Okno konzole "tickle" najdete v dolní části IDE. Základní vlastnost IDE je překlad operací GUI na příkazy konzole tcl skriptu, pokročilejší uživatel se může částečně oprostit od grafického ovládání ve prospěch přesných příkazů konzole.

![tickle](./assets/Tcl_Console.PNG)