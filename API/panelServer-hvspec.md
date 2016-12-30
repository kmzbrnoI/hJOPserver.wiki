# Specifikace hnacího vozidla [panel serveru](panelServer)

V komunikaci panel serveru se často odesílají data popisující hnací vozidlo.
Proto vznikl univerzální formát pro přenos dat hnacího vozidla, resp. dva
formáty:

 * základní specifikace hnacího vozidla,
 * plná specifikace hnacího vozidla.

## Základní specifikace hnacího vozidla

Jednořádkový řetězec ve formátu:

```
název|majitel|označení|poznámka|DCC adresa|třída|číslo soupravy|
orientace stanovište A|funkce|rychlost ve stupních|rychlost km/h|směr|
id oblasti řízení|
```

 * `DCC adresa` je číslo v rozsahu 0-9999.
 * `Třída` je číslo popisující třídu hnacího vozidla:
   - 1 = parní
   - 2 = diesel
   - 3 = motorová
   - 4 = elektrická
 * `Číslo soupravy` je buď `-` (spojovník), pokud hnací vozidlo není na žádné
   soupravě, nebo číslo soupravy, na které je hnací vozidlo přiřazeno.
 * `Stanoviště A` hnacího vozidla:
   - 0 = v lichém směru
   - 1 = v sudém směru
 * `funkce` je 29 binárních číslic za sebou vyjadřující stav funkcí F0-F28.
 * `Rychlost ve stupních` je číslo v rozsahu 0-28.
 * Rychlost v km/h je celé nezáporné číslo.
 * Směr:
   - 0 = vpřed
   - 1 = vzad
 * `id oblasti řízení` je id té OŘ, ve které se hnací vozidlo momentálně nachází.

## Plná specifikace hnacího vozidla

Plná specifikace hnacího vozidla se skládá ze základní specifikace hnacího
a přiřetězených datech o POM:

```
{[{automat-cv1|automat-cv1-value}][{...}]...}|{[{ruč-cv1|ruč-cv1release}][{...}]...}|
```

