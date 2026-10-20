# Náklad

Obrazovka **Náklad** (`C`) ukazuje mřížku nákladového prostoru. Zboží leží v **kontejnerech** různých velikostí (2×2, 2×1, 1×1).

![Náklad](https://raw.githubusercontent.com/Luquas95/Driftline/main/docs/screenshots/desktop-cargo.png)

## Mřížka

- Počet buněk dává trup a moduly **nákladový prostor**.
- Kontejnery přesuneš tažením (myší i prstem). Otočíš je klávesou `R`, kliknutím na vybraný kontejner nebo dalším klepnutím.
- Tlačítko **Uspořádat** srovná kontejnery automaticky.
- Nové zboží se nejdřív doplní do rozpracovaných kontejnerů stejného druhu.

## Přetížení

Pod mřížkou je navíc **přetížený řádek** mimo trup. Zboží se tam vejde, ale:
- posádka spotřebuje víc zásob (+12 % za každou přetíženou buňku),
- roste šance na nehodu při skoku.

Přetížení je na krátkou cestu užitečné, na dlouhou trasu ho nepoužívej.

## Zvláštní zboží

| Štítek | Co znamená |
|---|---|
| **Chlazené** | musí ležet v buňkách **chladicího prostoru** |
| **Citlivé** | musí ležet v buňkách **zabezpečeného prostoru** |
| **Zkazitelné** | časem ztrácí hodnotu, nakonec se zkazí a zmizí |
| **Nebezpečné** | při nehodě poškodí trup víc |
| **Nelegální** | na slušných stanicích hrozí celní kontrola (viz [[Obchod]]) |

Bez potřebného modulu ti obchod chlazené nebo citlivé zboží neprodá.

## Hmotnost

Každé zboží něco váží. Těžší loď spotřebuje víc paliva na světelný rok a má **kratší dolet**. Plánovač trasy na mapě i náhled obchodu s hmotností počítají.

## Zboží v zakázkách

Náklad ze zakázek (přeprava, záchrana) je označený a prodat ho nejde. Když loď zničí nebo zakázka propadne, zboží zmizí.
