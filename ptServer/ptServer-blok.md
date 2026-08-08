PT server :: Bloky
==================

## Endpointy

### GET /blocks

 * Endpoint vrací všechny bloky.
 * Parametry:
   - `station=id` – vrací jen bloky v dané stanici,
   - `type=typ` – vrací jen bloky daného typu,
   - `state=[Boolean]` – jestli vrátit s bloky i jejich stav.

```json
{
    "blocks": [
        {...}, {...}, ...
    ]
}
```

### GET /blocks/{id}

 * Endpoint vrací blok `id`.
 * Parametry:
   - `state=[Boolean]` – jestli vrátit s bloky i jejich stav.

```json
{
    "block": {
        ...
    }
}
```

### GET /blockState/{id}

 * Endpoint vrací stav bloku `id`.
 * Parametry: žádné.

```json
{
    "blockState": {
        ...
    }
}
```

### PUT /blockState/{id}

 * Endpoint umožňuje změnit stav bloku `id`.
 * Odpovědí je nový stav bloku.
 * Stav bloku se mění posláním nového kýženého stavu v těle požadavku.
 * Není třeba uvést všechny položky, stačí pouze ty, které chcete změnit.

```json
{
    "blockState": {
        ...
    }
}
```


## Specifikace objektu `blok`

Každý objekt `blok` obsahuje tato data:
```json
"name": string,
"id": integer,
"type": ("turnout", "track", "ir", "signal", "crossing", "railway", ...),
"areas": [list_of_area_ids]
```

### Blok výhybka

#### GET data

Blok výhybka přidává tato data:
```json
"coupling": integer,
"lock": integer,
"track": integer,
"rcs": {
    "in+": {"board": integer, "port":integer},
    "in-": {...},
    "out+": {...},
    "out-": {...}
}
```

Stav bloku výhybka vždy obsahuje tato data:
```json
"position": ("off", "none", "+", "-", "both"),
```

Stav bloku výhybka může obsahovat tato data:
```json
"note": string,
"lockout": string
```

 * Štítek (`note`) je uveden, pokud je neprázdný.
 * Výluka (`lockout`) je uvedena, pokud je neprázdná.

#### PUT data

Na bloku výhybka je možné změnit:

```json
"position": ("+", "-"), # přestaví výhybku do požadované polohy
"note": string, # nastavení štítku
"lockout": string, # nastavení výluky
"positionSim": ("+", "-", "none", "both"), # nastavení simulovaných vstupů na požadovanou polohu (pouze pokud RCS knihovna umožňuje simulaci)
```


### Blok úsek

#### GET data

Blok úsek a traťový úsek vždy přidává tato data:
```json
"booster": string,
"maxTrains": integer,
"stationTrack": boolean,
"rcs": [
    {
        "board": integer,
        "port": integer
    },
    ...
]
```

Blok úsek může přidávat tato data:
```
"loop": boolean
"length": integer,
"trackName": string
```

 * Smyčkový úsek je vyplněn právě tehdy, je-li `true`.

RCS vstupy značí RCS vstupy jednotlivých sekcí úseku.

Stav bloku úsek vždy obsahuje tato data:
```json
"state": ("off", "none", "free", "occupied")
"sections": [
    ("off", "none", "free", "occupied"),
    ("off", "none", "free", "occupied"),
    ...
]
"power": bool,
"shortCircuit": bool,
"dcc": bool,
"lock": integer
```

Stav bloku úsek může obsahovat tato data:
```json
"note": string,
"lockout": string,
```

 * Štítek (`note`) je uveden, pokud je neprázdný.
 * Výluka (`lockout`) je uvedena, pokud je neprázdná.

#### PUT data

Na bloku úsek/traťový úsek je možné změnit:

```json
"note": string, # nastavení štítku
"lockout": string, # nastavení výluky
"state": ("free", "occupied"), # nastavení simulovaných vstupů na požadovaný stav (pouze pokud RCS knihovna umožňuje simulaci)
"sections": [("free", "occupied"), ...] # nastavení simulovaných vstupů na požadovaný stav (pouze pokud RCS knihovna umožňuje simulaci)
```


### Blok IR čidlo

#### GET data

Blok IR vždy přidává tato data:
```json
"rcs": {
    "board": integer,
    "port": integer
}
```

RCS vstup je právě jeden a značí onen jeden RCS vstup pro IR čidlo.

Stav bloku IR obsahuje tato data:
```json
"state": ("off", "none", "free", "occupied")
```

Pozor: Bloky typu IR neví, v jaké jsou stanici, tudíž na ně nefunguje filtr
stanic v GET požadavku (bloky IR se vůbec neobjeví ve výsledku).

#### PUT data

Na bloku IR je možné změnit:

```json
"state": ("free", "occupied") # nastavení simulovaného vstupu na požadovaný stav (pouze pokud RCS knihovna umožňuje simulaci)
```


### Blok rozpojovač

#### GET data

Blok Rozpojovač vždy přidává tato data:
```json
"rcs": {
    "board": integer,
    "port": integer
}
```

Stav bloku Rozpojovač obsahuje tato data:
```json
"state": ("off", "not_selected", "mounting", "active")
```

* *off*: blok rozpojovače neaktivní.
* *not_selected*: rozpojovač nevybrán v panelu.
* *mounting*: rozpojovač se chystá na aktivaci.
* *active*: rozpojovač má aktivní výstup.

Stav je možné měnit PUT příkazem, je možné nastavit stavy: `not_selected`,
`mounting`, `active`.

#### PUT data

Žádná.

### Další bloky

Specifikace zatím nedoplněna, ale posílají se všechny typy bloků.

