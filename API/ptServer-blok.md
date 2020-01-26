# PT server :: Objekt `blok`

Každý objekt `blok` obsahuje tato data:
```
nazev: string,
id: integer,
typ: ("vyhybka", "usek", "ir", "scom", "prejezd", "trat", "uvazka", "zamek", "rozpojovac", "tratUsek", "vystup"),
```

Význam RCS portů je u každého bloku jiný, viz níže.


## Blok výhybka

Blok výhybka přidává tato data:
```
spojka: integer,
zamek: integer,
usek: integer,
zamekPoloha: ("+", "-"),
rcs: {
    "vstup+": {board: integer, port:integer},
    "vstup-": {...},
    "vystup+": {...},
    "vystup-": {...}
}
```

RCS vstupy značí v uvedeném pořadí toto:
 1. detekce koncové polohy +
 2. detekce koncové polohy -
 3. nastavení polohy +
 4. nastavení polohy -

Stav bloku výhybka vždy obsahuje tato data:
```
poloha: ("vypnuto", "zadna", "+", "-", "obe"),
```

Stav bloku výhybka může obsahovat tato data:
```
stitek: string,
vyluka: string
```

 * Štítek je uveden, pokud je neprázdný.
 * Výluka je uvedena, pokud je neprázdná.


## Blok úsek

Blok úsek vždy přidává tato data:
```
delka: integer,
zesilovac: string,
rcs: [
    {
        board: integer,
        port: integer
    },
    ...
]
```

Blok úsek může přidávat tato data:
```
smyckaUsek: boolean
```

 * Smyčkový úsek je vyplněn právě tehdy, je-li `true`.

RCS vstupy značí RCS vstupy jednotlivých sekcí úseku.

Stav bloku úsek vždy obsahuje tato data:
```
stav: ("vypnuto", "zadny", "uvolneno", "obsazeno")
sekce: [
    ("vypnuto", "zadny", "uvolneno", "obsazeno"),
    ("vypnuto", "zadny", "uvolneno", "obsazeno"),
    ...
]
napajeni: bool,
zkrat: bool,
dcc: bool
```

Stav bloku úsek může obsahovat tato data:
```
stitek: string,
vyluka: string,
```

 * Štítek je uveden, pokud je neprázdný.
 * Výluka je uvedena, pokud je neprázdná.


## Blok IR čidlo

Blok IR vždy přidává tato data:
```
rcs: {
    board: integer,
    port: integer
}
```

RCS vstup je právě jeden a značí onen jeden RCS vstup pro IR čidlo.

Stav bloku IR obsahuje tato data:
```
stav: ("vypnuto", "zadny", "uvolneno", "obsazeno")
```

Pozor: Bloky typu IR neví, v jaké jsou stanici, tudíž na ně nefunguje filtr
stanic v GET požadavku (bloky IR se vůbec neobjeví ve výsledku).


## Blok Rozpojovač

Blok Rozpojovač vždy přidává tato data:
```
rcs: {
    board: integer,
    port: integer
}
```

Stav bloku Rozpojovač obsahuje tato data:
```
stav: ("vypnuto", "not_selected", "mounting", "active")
```

* *vypnuto*: blok rozpojovače neaktivní.
* *not_selected*: rozpojovač nevybrán v panelu.
* *mounting*: rozpojovač se chystá na aktivaci.
* *active*: rozpojovač má aktivní výstup.

Stav je možné měnit PUT příkazem, je možné nastavit stavy: `not_selected`,
`mounting`, `active`.
