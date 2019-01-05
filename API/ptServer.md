# PT server v1.1.0

PT server je http server implementující REST API. Jeho účel je
 * umožnit vzdálenou správu hJOPserveru,
 * poskytnout rozhraní k řízení kolejiště pro studenty MENDELU.

S PT serverem se komunikuje ve formátu JSON. Veškerá dokumentace, jména
endpointů, atributů a ostatně všeho jsou v češtině.

PT server je zakompilovaný v základní verzi hJOPserveru, avšak automaticky
se nespouští. PT server nevyžaduje žádnou autentizaci, což by mělo být, vzhledem
k vypnutému serveru by default, únosně bezpečné.

## Funkcionalita

PT server umožňuje toto:

 * dotazovat server na data a stav,
   - bloků,
   - hnacích vozidel,
 * přestavit výhybku,
 * řídit hnací vozidlo na základě adresy.

## Technická specifikace

 * Se serverem se komunikuje výhradně v kódování UTF-8.
 * Server na každý požadavek vrací 200 OK.
 * Defaultní port serveru je 5823.
 * Chyby při zpracování požadavků jsou zaneseny do odpovědi jako `errors` objekt.
   Viz [specifikace](http://jsonapi.org/format/#error-objects)
 * Při požadavcích, které obsahují tělo (PUT, POST, ...), je nutné nastavit
   hlavičku `Content-type` na hodnotu `application/json`. Požadavek s jiným
   `Content-type` nebude zpracován.
 * Požadavky nesmí obsahovat UTF-8 BOM. Odpovědi serveru neobsahují UTF-8 BOM.

## JSON data

Následující stránky obsahují specifikace objektů posílaných v požadavcích a
odpovědích.

 * [Blok](ptServer-blok)
 * [Stanice](ptServer-stanice)
 * [Hnací vozidlo](ptServer-lok)

## Obecné poznámky

Kdykoliv je v GET parametru předáván argument typu `Boolean`, může
parametr nabývat hodnot:
 * `true`/`false` v jakékoliv velikosti písmen
  (napr. `tRue` je také validní), nebo
 * `0`/`1`.

## Konfigurace serveru

PTserver má záznam v konfiguračním souboru `data/Konfigurace.ini`:

```
[PTServer]
port=5823
compact=0
```

U serveru je možné změnit jeho port a jestli mají být odpovědi serveru kompaktní.

## Endpointy serveru

### GET /bloky
 * Endpoint vrací bloky.
 * Parametry:
  - `stanice=id` – vrací jen bloky v dané stanici,
  - `typ=typ` – vrací jen bloky daného typu,
  - `stav=[Boolean]` – jestli vrátit s bloky i jejich stav.

```
{
	"bloky": [
		{...}, {...}, ...
	]
}
```

### GET /bloky/id
 * Endpoint vrací blok `id`.
 * Parametry:
  - `stav=[Boolean]` – jestli vrátit s bloky i jejich stav.

```
{
	"blok": {
		...
	}
}
```

### GET /blokStav/id
 * Endpoint vrací stav bloku `id`.
 * Parametry: žádné.

```
{
	"blokStav": {
		...
	}
}
```

### PUT /blokStav/id
 * Endpoint umožňuje změnit stav bloku `id`.
 * Odpovědí je nový stav bloku.
 * Stav bloku měníme posláním nového kýženého stavu v těle požadavku.

```
{
	"blokStav": {
		"poloha": "-"
	}
}
```

Akceptované atributy pro blok výhybka:
 * `poloha` = ("+", "-")

### GET /stanice
 * Endpoint vrací seznam stanic.
 * Parametry: žádné.

```
{
	"stanice": [
		{...}, {...}, ...
	]
}
```

### GET /stanice/id
 * Endpoint vrací stanici s id `id`.
 * Parametry: žádné.

```
{
	"stanic": {
		...
	}
}
```

### GET /loks
 * Endpoint vrací seznam lokomotiv.
 * Parametry:
  - `aktivni=[Boolean]` – jestli vrátit jen aktivní lokomotivy.
    Pokud není argument přítomný, vrátí všechny loko, pokud je přítomný, vrátí
    jen aktivní/neaktivní.
  - `stav=[Boolean]` – jestli vrátit s lokomotivami i jejich stavy.

```
{
	"loks": [
		{...}, {...}, ...
	]
}
```

### GET /loks/addr
 * Endpoint vrací lokomotivu s adresou `addr`.
 * Parametry:
  - `stav=[Boolean]` – jestli vrátit s lokomotivou i její stav.


```
{
	"lok": {
		...
	}
}
```

### GET /lokStav/addr
 * Endpoint vrací stav lokomotivy s adresou `addr`.
 * Parametry: žádné.

```
{
	"lokStav": {
		...
	}
}
```

### PUT /lokStav/addr
 * Endpoint umožňuje změnit stav lokomotivy s adresou `addr`.
 * Odpovědí je nový stav lokomotivy.
 * Stav lokomotivy měníme posláním nového kýženého stavu v těle požadavku.
 * Kýžený stav se od aktuálního stavu může lišit ve více parametrech, server
   se v takovém případě pokusí udělat nejlepší možnou akci.

```
{
	"lokStav": {
		"rychlostStupne": 15
	}
}
```

Akceptované atributy:
 * `rychlostStupne`
 * `rychlostKmph`
 * `smer`
 * `stavFunkci`

Atributy lze kombinovat. Pokud je zadáno `rychlostStupne` i `rychlostKmph`,
vybere se `rychlostStupne`. `rychlostKmph` je v takovém případě ignorováno.

## Historie revizí

 * v1.0.0: první verze PT serveru
 * v1.1.0: sekce `mtb` nahrazena sekcí `rcs`