# Panel server

Panel server je server implementující jednoduchý textový protokol vlastního
návrhu.

Panel server je primární komunikační kanál pro připojené klienty, umožňuje
připojení panelů, regulárů, debugovacích nástrojů apod. Panel server umožňuje
komunikaci v obou směrech (server → klient, klient → server).

Panel server je zakompilovaný přímo v hJOPserveru, spouští se automaticky při
spouštění systémů. Panel server pro většinu příkazů vyžaduje autentizaci.

## Technická specifikace

 * Se serverem se komunikuje výhradně v kódování UTF-8.
 * Defaultní port serveru je 5896.
 * Komunikace probíhá ve zprávách. Zpráva je jeden řádek ukončený dvojicí
   znaků CR LF.
 * Každá strana může posílat zprávy kdykoliv uzná za vhodné, žádná strana
   by neměla předpokládat, že na zprávu, která me ve specifikaci uvedeno, že
   na ni následuje odpověď, přijde odpověď hned jako další zpráva.

## Syntax zprávy

Každá zpráva se skládá z několika řetězců dohromady spojených znakem `;`
(středník). Řetězec sám může být složený z dalších podřetězců, toto je vždy
definováno u konkrétní zprávy níže.

Příklad:

```
-;MOD-CAS;STOP;
```

je validní zpráva skládající se z řetězců:

 0. `-`
 1. `MOD-CAS`
 2. `STOP`

Středník na konci zprávy je nepovinný.

**Pozor**: zpráva může obsahovat prázdný řetězec, např. `-;VYL;;AC;`, kde prázdný
řetězec mezi dvěma středníky musí být korektně naparsován jako prázdné pole a
text `AC` musí být naparsován jako text na indexu 3 (při indexování zleva od nuly).

**Pozor**: Protokol spoléhá na konkrétní pozicích řetězců, je proto nutné příchozivší
text správně parsovat!

### Nedělitelný text

Text uvedený ve složených závorkách se nedělí!

Příklad:

```
-;VYL;{ahoj;baba}
```

je naparsován takto:

 0. `-`
 1. `VYL`
 2. `ahoj;baba`

nikoliv takto:

 0. `-`
 1. `VYL`
 2. `{ahoj`
 3. `baba}`

Protože protokol obsahuje několik speciálních znaků (zatím víme jen o středníku),
ale v budoucnu se objeví další oddělovače, je nutné escapsovat text od uživatele
právě pomocí složených závorek. Tím se předejde tomu, co je v terminologii webů
nazváno SQL injection.

**Váš program by měl všechny vstupy od uživatele zavírat do složených závorek
a neumožnit uživateli zadat složené závorky!**

Uživateli také zakažte vložit znak nového řádku. Znaky

 1. `{`
 2. `}`
 3. newline

jsou jediné tři znaky, které je potřeba uživateli zakázat vložit.

Všimněte si také, že poslední příklad naparsoval text `{ahoj;baba}` jako
`ahoj;baba`, nikoliv jako `{ahoj;baba}`. Toto chování je správné a chtěné!
Vaše parsovátko by s ním mělo počítat

Je také nutné počítat s vnořenými řetězci. Příklad:

```
-;SOB;{LOS;KLOKAN;{VEDRO;VUL}};
```
je naparsován takto:

 0. `-`
 1. `SOB`
 2. `LOS;KLOKAN;{VEDRO;VUL}`

Po zavolání parsovátka na 2. položku je naparsováno:

 0. `LOS`
 1. `KLOKAN`
 2. `VEDRO;VUL`

Řetězec `VEDRO;VUL` lze opět parsovat dále.

Teď si jistě dovedete představit hezké rekurzvní parsovátko, které vyrváří
slovníkovou strukturu. Toto ale není dobrý nápad, protože některé zprávy mají
jiné oddělovače. Příklad:

```
-;TEST;{AHOJ|BABA}
```

## Sémantika zprávy

TODO

## Popis specifikace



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
