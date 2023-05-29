# Technická dokumentace

## Struktura repositáře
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

## Slovníček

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

Krátký průvodce IDE Vivado:
- [Základní pojmy](Základní_pojmy_IDE_Vivado.md)
- [Spuštění simulace](./Spuštění simulace)

Otestování návrhu procesoru v simulaci
- [Testování procesoru](./Testování)
- [Nahrání jiného programu do simulace](./Nahrání_jiného_programu_do_simulace)

Vytváříme vlastní program:
1. [Programování v assembly pro RISC-V](./Programování_v_asembly)
2. [Otestování vlastního programu před spuštěním](Otestování_programu)
3. [Překlad zdrojových kódů pro RISC-V](./Překlad_zdrojových_kódů_pro_RISC-V)

## Zdroje:
- https://stackoverflow.com/questions/74231514/how-to-install-riscv32-unknown-elf-gcc-on-debian-based-linuxes
- https://stackoverflow.com/questions/31390127/how-can-i-compile-c-code-to-get-a-bare-metal-skeleton-of-a-minimal-risc-v-assemb
- https://web.eecs.utk.edu/~smarz1/courses/ece356/notes/assembly/




