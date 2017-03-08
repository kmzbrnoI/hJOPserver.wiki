# Staniční hlášení

**Pozor: toto je pouze návrh protokolu, tento protokol zatím není implementován!**

Tato stránka popisuje komunikační protokol modulu staničního hlášení, který
je typický vestavěný do stanice, a hJOPserveru.

## Obecné informace

 * TODO: jak modul staničního hlášení skenuje hJOPservery?

Modul staničního hlášení se připojuje k Panel serveru hJOPserveru a poslouchá
na příchozivší požadavky na přehrání hlášení.

Všechny příkazy staničního hlášení jsou prefixovány řetězcem <code><u>oř</u>;SH;</code>.

## Workflow

TODO

## Server → klient

### <code><u>oř</u>;SH;PRIJEDE;</code>
### <code><u>oř</u>;SH;ODJEDE;</code>
### <code><u>oř</u>;SH;PROJEDE;</code>

## Klient → server

### <code><u>oř</u>;SH;REGISTER;</code>
 * Registruje staniční hlášení pro oblast řízení *oř*.

### <code><u>oř</u>;SH;UNREGISTER;</code>
 * Zruší registraci staničního hlášení pro oblast řízení *oř*.

