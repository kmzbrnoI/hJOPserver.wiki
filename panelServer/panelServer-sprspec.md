# Specifikace soupravy [panelServeru](panelServer)

Souprava je specifikována následujícím řetězcem:

```
číslo;počet vozů;poznámka;směr_Lsměr_S;délka;typ;[{HV1},{HV2},...];výchozí stanice;cílová stanice;hlášení;max_rychlost
```

 - `smerLsmerS` je jeden z řetězců: `L`, `S`, `LS` značící povolený směr soupravy.
 - max_rychlost může být prázdná, v takovém případě není žádné omezení na maximální
   rychlost soupravy.

