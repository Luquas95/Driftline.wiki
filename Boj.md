# Boj

Boj není povinný. Obchodní a průzkumná hra je bez něj plně hratelná, ale vesmír není vždy bezpečný.

## Střety

Po skoku tě může zastavit:
- **pirát** (častěji na okraji a s cenným nákladem),
- **lovec odměn** (když máš špatnou pověst),
- **celnice** (když vezeš nelegální zboží),
- **vrak s obranou** nebo **zvíře** (fauna na okraji).

**Hrozbu** každého systému a celé trasy vidíš na mapě. Prvních pár dní hry jsou střety vzácnější.

![Dialog střetu](https://raw.githubusercontent.com/Luquas95/Driftline/main/docs/screenshots/desktop-encounter.png)

Dialog střetu nabídne podle situace:
- **Bojovat.**
- **Utéct.** Šance závisí na pilotovi.
- **Zaplatit výkupné.**
- **Vyjednávat.** Pomůže obchodník v posádce.
- **Vyhnout se.** U vraků a zvířat.

## Jak boj probíhá

Boj běží **v reálném čase a jde kdykoli pozastavit** (mezerník). Tvoje loď i protivník jsou rozdělení na **místnosti** podle modulů.

![Boj](https://raw.githubusercontent.com/Luquas95/Driftline/main/docs/screenshots/desktop-combat.png)

### Energie

Výkon reaktoru rozdělíš mezi **zbraně, štíty, motory, podporu života a ostatní**. Ovládáš to tlačítky − / + nebo klávesami `Q W E R T` (se Shiftem ubereš).

- víc energie do zbraní: rychlejší nabíjení,
- do štítů: rychlejší dobíjení,
- do motorů: lepší úhyb a rychlejší nabití skoku,
- do podpory života: obnova kyslíku.

### Zbraně a cíle

Vyber zbraň (`1`–`9` nebo klepnutím) a klikni na **místnost nepřítele**, na kterou má střílet. Zásah do zbraní nebo štítů protivníka ho oslabí, zásah do reaktoru mu vezme energii.

| Zbraň | Proti štítu | Proti trupu | Zvláštnost |
|---|---|---|---|
| Energetická | silná | střední | zapaluje |
| Kinetická | slabá | silná | prorazí trup |
| Raketomet | **projde štítem** | střední | spotřebuje rakety z nákladu (koupíš je ve stanici) |
| Iontová | silná | žádná | dočasně vyřadí systém |
| Dronový hangár | | | útočné a obranné drony |
| Teleportér | | | přenese posádku na nepřátelskou loď (abordáž) |

Zbraně se **zahřívají**. Při přehřátí se vypnou zbraně i štíty, dokud loď nevychladne. Pomáhají chladiče a inženýr.

### Posádka v boji

Členy posádky přesouváš do místností tažením nebo klepnutím na člena a pak na místnost.

- **Inženýři** opravují systémy, hasí požáry a utěsňují průrazy.
- **Lékař** léčí zraněné.
- **Střelec** u zbraní zrychlí nabíjení.
- Volní členové hasí a opravují sami.

**Požár** se šíří do sousedních místností a ničí systémy i posádku. **Průraz** odsává kyslík a bez kyslíku posádka trpí. Podpora života kyslík doplňuje.

### Útěk

Tlačítkem **Útěk** (`F`) začneš nabíjet skok. Trvá to podle energie motorů a pilota a stojí desetinu nádrže paliva. Pak z boje zmizíš.

### Auto-boj

Tlačítko **Auto** (`A`) předá řízení počítači. V nastavení můžeš zapnout, aby se slabé střety s jednou lodí vyřešily samy.

## Po boji

**Kořist**: kredity, zboží, kovy z vraku, někdy celý modul a zbylé rakety. Vítězství přinese posádce zkušenosti. Boj s piráty zlepší pověst, útok na celnici ji výrazně zhorší.

**Chamtivý pirát** může uprostřed boje požadovat část nákladu. Zaplať, nebo bojuj dál.

Když loď zničí, rozhoduje **pojištění** (viz [[Loď a moduly|Loď-a-moduly]]).

## Tipy

- Na začátku se bojům vyhýbej: kupuj levné štíty a raději uteč.
- Jeden štít a jedna zbraň stačí na slabé piráty.
- Proti silným štítům použij **rakety** nebo **iontovou zbraň**.
- Nejdřív sestřel nepříteli **zbraně**, pak teprve trup.
- V nastavení můžeš zapnout **pozastavení boje při každém výběru**. Na mobilu se to hodí.
