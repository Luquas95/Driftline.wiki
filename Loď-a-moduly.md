# Loď a moduly

Obrazovka **Loď** (`L`) ukazuje rozložení slotů, moduly, energetickou bilanci, vlastnosti lodi a pojištění.

![Loď](https://raw.githubusercontent.com/Luquas95/Driftline/main/docs/screenshots/desktop-ship.png)

## Trup a sloty

Každý trup má mřížku slotů:
- **Jádrové sloty** pro reaktor, podsvětelný motor, skokový pohon, podporu života a senzory. Bez nich loď neletí.
- **Volné sloty** velikosti **S**, **M** a **L** pro cokoli dalšího.

Modul se vejde do slotu **stejné nebo větší** velikosti. Větší modul je silnější, ale dražší a těžší.

Trup vyměníš v **loděnici** ve stanici. Náhled ukáže cenu po započtení staré lodi a jestli se ti vejde náklad. Některé trupy prodávají jen stanice s lepší loděnicí. Frakce mají **exkluzivní lodě** pro své přátele a členy (viz [[Frakce]]).

## Moduly

| Modul | K čemu je |
|---|---|
| Reaktor | dává energii všem ostatním modulům |
| Podsvětelný motor | rychlost letu uvnitř systému |
| Skokový pohon | skoky mezi systémy (rychlost a spotřeba paliva) |
| Podpora života | kyslík pro posádku (důležitý v boji) |
| Senzory | dosah, odhalování těles při skenu |
| Nákladový prostor | víc buněk nákladu |
| Palivová nádrž | větší dolet |
| Chladicí prostor | buňky pro chlazené zboží |
| Zabezpečený prostor | buňky pro citlivé zboží, ukrytí pašovaného zboží |
| Ubikace | lůžka pro posádku a cestující |
| Těžební laser, Sběrač plynu | těžba (viz [[Průzkum a těžba|Průzkum-a-těžba]]) |
| Rafinerie | zpracuje rudu na cennější kovy |
| Skener povrchu, Odpalovač sond | průzkum těles |
| Opravárenský modul | opravy ve vesmíru z náhradních dílů |
| Štít | pohlcuje poškození |
| Zesilovač | zesílí sousední moduly |
| Chladič | sousedům sníží opotřebení a spotřebu |
| Zbraně | energetická, kinetická, raketomet, iontová, dronový hangár, teleportér (viz [[Boj]]) |

**Třídy kvality** E, D, C, B a A: vyšší třída má silnější hlavní vlastnost, nižší spotřebu a pomalejší opotřebení. Třída A stojí asi trojnásobek ceny třídy C.

V loděnici před koupí vidíš **změnu vlastností** lodi (zeleně lepší, červeně horší). Koupený modul jde do **skladu**, odkud ho namontuješ na obrazovce Loď nebo v loděnici. Modul můžeš také **vyjmout do skladu**, **prodat** nebo **rozebrat** na kovy a náhradní díly.

## Energie

Reaktor má omezený výkon. Některé moduly berou energii **trvale** (senzory, podpora života, štít, chladicí prostor, ubikace…), jiné jen **při činnosti** (motor a skokový pohon při skoku, laser při těžbě, skener při skenování). Obrazovka Loď ukazuje čtyři bilance:

- **skok**: trvalá spotřeba + motor + skokový pohon,
- **těžba**: trvalá spotřeba + laser (a rafinerie nebo sběrač),
- **skenování** a **opravy**.

Když energie nestačí, činnost nejde provést. Pomůže silnější reaktor, nebo **vypnutí** modulu, který zrovna nepotřebuješ. Reaktor a podporu života vypnout nejde.

## Sousedství

**Zesilovač** zlepšuje hlavní vlastnost modulů, které s ním sousedí hranou (ne rohem). **Chladič** sousedům snižuje opotřebení a spotřebu. Rozmístění modulů má proto smysl promyslet.

## Opotřebení a opravy

Každý modul má stav 0–100 %. Nad 60 % funguje naplno, pod tím slábne a při 0 % přestane fungovat. Opotřebení přibývá skoky, těžbou, skenováním a nehodami. Opotřebená loď má také **víc nehod**.

- Ve stanici opravíš loď v záložce **Opravy** (trup i jednotlivé moduly, nebo vše najednou).
- **Opravárenský modul** opravuje i ve vesmíru, spotřebovává ale **náhradní díly** z nákladu.

## Nehody a pojištění

Při skoku může dojít k **nehodě**: únik paliva, poškození modulu, zásah do trupu, ztráta nákladu nebo únik nebezpečného zboží. Riziko roste s opotřebením, přetížením, délkou skoku a nebezpečností oblasti.

**Pojištění** stojí malé denní pojistné. Když o loď přijdeš:
- **s pojištěním** se probudíš v poslední stanici, zaplatíš spoluúčast, trup a jádrové moduly zůstanou (při plném krytí všechny moduly), náklad a zakázky ztratíš;
- **bez pojištění** dostaneš základní loď a přijdeš o polovinu kreditů.

Když pojistné nezaplatíš, pojištění propadne. Obnovit ho jde ve stanici.
