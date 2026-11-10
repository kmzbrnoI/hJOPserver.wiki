# Specifikace vlaku [panelServeru](panelServer)

Vlak specifikován následujícím řetězcem:

```
číslo;počet vozů;poznámka;směr_Lsměr_S;délka;typ;[{HV1},{HV2},...];výchozí stanice;cílová stanice;hlášení;max_rychlost;jméno bloku čela;odstavený vlak
```

 - `smerLsmerS` je jeden z řetězců: `L`, `S`, `LS` značící povolený směr vlaku.
 - max_rychlost může být prázdná, v takovém případě není žádné omezení na maximální
   rychlost vlaku.
 - `odstavený vlak` je 0/1
