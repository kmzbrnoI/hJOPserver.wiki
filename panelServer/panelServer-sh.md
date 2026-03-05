# Staniční hlášení

Tato stránka popisuje komunikační protokol modulu staničního hlášení, který
je typický vestavěný do stanice, a hJOPserveru.

## Obecné informace

Modul staničního hlášení se připojuje k Panel serveru hJOPserveru a poslouchá
na příchozivší požadavky na přehrání hlášení.

Všechny příkazy staničního hlášení jsou prefixovány řetězcem
<code><u>area</u>;SH;</code>.

Modul staničního hlášení umožňuje používat libovolné množství sad zvuků, mezi
kterými lze přepínat příkazy ze serveru.

## Workflow

 1. Modul staničního hlášení se připojí k WiFi síti, kterou má uvedenou
    v konfiguraci.
 2. Modul staničního hlášení vyhledá hJOPservery v lokální síti pomocí
    broadcastu do lokální sítě.
 3. Pokud nalezne běžící hJOPserver, ke kterému se má podle konfigurace
    připojovat, připojí se k němu a zaregistruje staniční hlášení. Jinak
    poslouchá na UDP discovery portech a čeká na aktivaci serveru (a odesílá
    UDP požadavek každých 20 s).
 4. Po připojení k hJOPserveru poslouchá na příkazy ze serveru, kontroluje
    existenci spojení.


## Definice soupravy

Staniční hlášení definuje soupravu následujícím řetězcem:

```
číslo;typ;kolej;výchozí stanice;cílová stanice;/čas příjezdu/;/čas odjezdu/
```

Například:

```
608522;Os;1;Zd;Oc;9:22;9:25
```

Čas příjezdu a odjezdu jsou nepovinné parametry. Čas příjezdu a odjezdu může
být prázdný.

## Server → klient

### <code><u>area</u>;SH;REGISTER-RESPONSE;<u>stav</u>;/<u>kód chyby</u>/</code>
 * Odpověď na příkaz `REGISTER`.
 * `stav` je jeden ze stringů:
   - `OK`: registrace se povedla,
   - `ERR`: registrace se nepovedla, v dalším příkazu následuje kód chyby.

 * `kód chyby` může být:
   - `NONEXISTING_OR`: dopravna, kterou chce klient registrovat, neexistuje,
   - `ALREADY_REGISTERED`: dopravna, kterou chce klient zaregistrovat, již byla
     zaregistrována (a registrace je nadále platná),
   - `INTERNAL_ERROR`: vnitřní chyba serveru, více informací na serveru.

 * V případě odpovědi `ERR` server žádným způsobem neinformuje výpravčího, že staniční
   hlášení nebylo zaregistrováno. Pokud staniční hlášení není schopné pokračovat
   v registraci a chce o tom informovat výpravčího (mělo by chtít), musí odeslat
   příkaz `REGISTER-ERR` (viz níže).

### <code><u>area</u>;SH;UNREGISTER-RESPONSE;<u>stav</u>;/<u>kód chyby</u>/</code>
 * Odpověď na příkaz `UNREGISTER`.
 * `stav` je jeden ze stringů:
   - `OK`: odregistrace se povedla,
   - `ERR`: odregistrace se nepovedla, v dalším příkazu následuje kód chyby.

 * `kód chyby` může být:
   - `NONEXISTING_OR`: dopravna, kterou chce klient odregistrovat, neexistuje,
   - `NOT_REGISTERED`: dopravna, kterou chce klient odregistrovat, není pro tohoto
     klienta zaregistrována,
   - `INTERNAL_ERROR`: vnitřní chyba serveru, více informací na serveru.

### <code><u>area</u>;SH;PRIJEDE;{<i>souprava</i>}</code>
 * Požadavek na přehrání hlášení o příjezdu soupravy.

### <code><u>area</u>;SH;ODJEDE;{<i>souprava</i>}</code>
 * Požadavek na přehrání hlášení o odjezdu soupravy.

### <code><u>area</u>;SH;PROJEDE;{<i>souprava</i>}</code>
 * Požadavek na přehrání hlášení o průjezdu soupravy.

### <code><u>area</u>;SH;SPEC;[POSUN,NESAHAT,INTRO,SPEC1,SPEC2,SPEC3]</code>
 * Požadavek na přehrání speciálního hlášení.
 * Přehrává jeden celistvý soubor najednou, neprobíhá žádná syntéza.

### <code><u>area</u>;SH;SYNC</code>
 * Požadavek na aktualizaci lokální databáze zvuků.

### <code><u>area</u>;SH;CHANGE-SET;<u>sada</u></code>
 * Změnit aktuální sadu zvuků na <u>sada</u>.

### <code><u>area</u>;SH;SETS-LIST</code>
 * Požadavek na získání seznamu dostupných sad zvuků.


## Klient → server

### <code><u>area</u>;SH;REGISTER;<u>sada</u>;<u>verze</u></code>
 * Registruje staniční hlášení pro dopravnu *area*.
 * Modul používá sadu <u>sada</u> na verzi <u>verze</u>.
 * Na tento příkaz server vždy odpoví příkazem `REGISTER-RESPONSE`

### <code><u>area</u>;SH;REGISTER-ERR;<u>chybová zpráva</u></code>
 * Staniční hlášení není možné inicializovat z důvodu <u>chybová zpráva</u>.

### <code><u>area</u>;SH;UNREGISTER;</code>
 * Zruší registraci staničního hlášení pro dopravnu *area*.

### <code><u>area</u>;SH;SYNC;STARTED;</code>
 * Informuje server o započaté synchronizaci zvuků.

### <code><u>area</u>;SH;SYNC;DONE;<u>sada</u>;<u>verze</u></code>
 * Synchronizace zvuků byla dokončena, repozitář zvuků je na verzi <u>verze</u>.

### <code><u>area</u>;SH;SYNC;ERR;<u>verze</u>;<u>chybová zpráva</u></code>
 * Synchronizace zvuků skončila s chybou <u>chybová zpráva</u>, repozitář
   zvuků je na verzi <u>verze</u>.

### <code><u>area</u>;SH;CHANGE-SET;[OK,ERR];/<u>chybová zpráva</u>/</code>
 * Odpověď na žádost na změnu sady hlášení.

### <code><u>area</u>;SH;SETS-LIST;{set1,set2,set3}</code>
 * Odpověď na požadavek na získání seznamu dostupných sad zvuků.
