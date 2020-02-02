# RCS XpressNET knihovna pro hJOP

**Tento návod zatím není hotový!**

Toto je návod pro použití RCS XpressNET knihovny v hJOP.

## Obsah

* [Základní informace]()
* [Adresování]()
* [Připojení]()
* [Aktivní porty]()
* [Návěstidla]()
* [FAQ]()

## Základní informace

Knihovna je určena pro řízení kolejiště a sběr informací z něj přes centrálu
komunikující protokolem XpressNET. Knihovna umožňuje řídit výhybky, návěstidla,
osvětlení, rozpojovače, přejezdy, ... a snímat stav obsazení kolejových obvodů
a polohy výhybek. Knihovna se v hJOP používá jako _RCS knihovna_.

Knihovna vyžaduje vlastní rozhraní k PC. hJOP vyžaduje druhé rozhraní pro
komunikaci s centrálou pro řízení vlaků. Je možné tedy použít tyto varianty:

 1. Oddělené centrály pro řízení příslušenství a trakce. Každá centrála má
    vlastní LI.
 2. Jedna centrála pro řízení příslušenství i trakce. K centrále jsou připojena
    dvě LI, která v počítači tvoří dva různé COM porty.

Tato knihovna umožňuje řídit tzv. _Accessorry dekodéry_, neboli _dekodéry
příslušenství_. Výstupní dekodéry bývají připojeny k DCC, vstupní dekodéry
(tzv. dekodéry zpětného hlášení) například ke sběrnici RS nebo S88.
