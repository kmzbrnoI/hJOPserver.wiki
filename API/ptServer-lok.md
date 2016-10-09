# PT server :: Objekt `loko`

Každý objekt `loko` obsahuje tato data:
```
adresa: integer,
nazev: string,
majitel: string,
oznaceni: string,
poznamka: string,
trida: ("parni", "diesel", "motor", "elektro"),
vyznamFunkci: [
    "svetla",
    "svetla zadni",
    ...
]
```

Každý stav lokomotivy obsahuje tato data:
```
rychlostStupne: integer,
rychlostKmph: integer,
smer: ("0", "1"),
stavFunkci: string,
stanovisteA: ("L", "S"),
najetoVpred: {
    metru: integer,
    bloku: integer
}
najetoVzal: {
    metru: integer,
    bloku: integer
```