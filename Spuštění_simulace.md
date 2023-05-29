# Simulace v IDE Vivado
## Spuštění simulace
Ve sloupci **Flow Navigator** v sekci **SIMULATION** zvolte **Run Simulation**. IDE se automatiky přepne do rozložení pro běh simulace. 

- Vytvoření nového okna simulace

V záložce **File** vyberte **Simulation Waveform** -> **New Configuration**. Vytvoří se vám prázdné okno simulace ke stejné testové sadě, do které můžete přemístit signály kýžené entity, které si přejete podrobně sledovat. 

## Okno simulace
![okno_simulace](./assets/okno_simulace.PNG)
Ve sloupci **Name** jsou názvy jednotlivých signálů. 
Sloupec **Value** obsahuje hodnotu signálů v daném čase simulace.

### Ikony pro práci s měřítkem

![Ikony](./assets/ikony_okna_signalu.PNG)

- Zoom in - přiblížení signálu,
- Zoom out - oddálení signálu,
- Zoom fit - zobrazení celého průběhu.

### Ovládání časové osy myší
- `kolečko myši` - posun nahoru/dolů,
- `shift + kolečko myši` - posun času,
- `ctrl + kolečko myši` - oddálení/přiblížení.

## Scope
![Scope](./assets/Scope.PNG)

Okno **Scope** ohsahuje hierarchický strom jednotlicých entit ze kterých se skládá simulace. 
Podokno **Objects** obsahuje simulovatelné signály vybrané entity návrhu.

- Přidání sledovaného signálu

Pokud chcete přidat do simulace další signál, nebo entitu. Vyberte její název v okně **Scope** (nebo následně v okně **Objects**) a přetáhněte jí do okna simulace do sloupečku **Name**. 

## Ovládání simulace
- Debugování

Při spuštění simulace lze umístit do kódu záchytné značky (*break point*), které zastaví vykonávaný program na daném řádku. 

Klávesa: F8 - umožňuje krokování.

- Restartování simulace:

Na horní liště klikněte na tlačítko `|< `, které vrátí simulaci do času 0. Nezapomeňte pro spuštění simulací zmáčknout tlačítko šipky pro simulování času.

- Zavření simulace:

Klikněte pravým tlačítkem myši na odrážku: **SIMULATION** ->**Close simulation**