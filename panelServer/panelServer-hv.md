# Manipulace s vozidly skrze [panel server](panelServer)

## Server → klient

### <code><u>area</u>;HV;ADD;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na přidání vozidla.

### <code><u>area</u>;HV;EDIT;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na úpravu vozidla.

### <code><u>area</u>;HV;REMOVE;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na smazání vozidla.

### <code><u>area</u>;HV;MOVE;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na přesun vozidla `addr` do jiné dopravny.

### <code><u>area</u>;HV;LIST;[<u>HV1</u>][<u>HV2</u>]...</code>
 * Seznam vozidel v dopravně `area`.
 * Seznam je odeslán na základě požadavku od klienta.
 * `HVn` je řetězec ve formátu [plné specifikace vozidla](panelServer-hvspec).

### <code>-;HV;ASK;addr:FOUND;<i>základní specifikace hv</i></code>
 * Odpověď na dotaz o existenci vozidla na kolejišti.

### <code>-;HV;ASK;addr;NOT-FOUND</code>


## Klient → server

### <code><u>area</u>;HV;ADD;<u>vozidlo</u></code>
 * Požadavek na přidání vozidla do databáze serveru.
 * `vozidlo` je řetězec ve formátu [specifikace vozidla](panelServer-hvspec).
   - Může být plná nebo základní specifikace.

### <code><u>area</u>;HV;EDIT;<u>specifikace vozidla</u></code>
 * Požadavek na úpravu vozidla.

### <code><u>area</u>;HV;REMOVE;<u>DCC adresa</u></code>
 * Požadavek na odstranění vozidla z databáze serveru.

### <code><u>area</u>;HV;MOVE;<u>addr</u>;<u>or_id</u></code>
 * Požadavek na přesun vozidla `addr` do dopravny `or_id`.

### <code><u>area</u>;HV;LIST</code>
 * Požadavek na získání seznamu vozidel v dopravně `area`.

### <code>-;HV;ASK;<u>addr</u></code>
 * Tázání se na existenci HV s adresou `addr`.
