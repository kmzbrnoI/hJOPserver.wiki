# Manipulace s hnacími vozidly skrze [panel server](panelServer)

## Server → klient

### <code><u>oř</u>;HV;ADD;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na přidání soupravy.

### <code><u>oř</u>;HV;EDIT;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na úpravu soupravy.

### <code><u>oř</u>;HV;REMOVE;<u>addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na smazání soupravy.

### <code><u>oř</u>;HV;MOVE;<u>lok_addr</u>;[ok,err];<u>message</u></code>
 * Odpověď na přesun lokomotivy `lok_addr` do jiné OŘ.

### <code><u>oř</u>;HV;LIST;[<u>HV1</u>][<u>HV2</u>]...</code>
 * Seznam hnacích vozidel v oblasti řízení `oř`.
 * Seznam je odeslán na základě požadavku od klienta.
 * `HVn` je řetězec ve formátu [plné specifikace hnacího vozidla](panelServer-hvspec).

### <code>-;HV;ASK;addr:FOUND;<i>základní specifikace hv</i></code>
 * Odpověď na dotaz o existenci HV na kolejišti.

### <code>-;HV;ASK;addr;NOT-FOUND</code>


## Klient → server

### <code><u>oř</u>;HV;ADD;<u>hnací vozidlo</u></code>
 * Požadavek na přidání hnacího vozidla do databáze serveru.
 * `hnací vozidlo` je řetězec ve formátu [specifikace hnacího vozidla](panelServer-hvspec).
   - Může být plná nebo základní specifikace.

### <code><u>oř</u>;HV;EDIT;<u>specifikace hnacího vozidla</u></code>
 * Požadavek na úpravu hnacího vozidla.

### <code><u>oř</u>;HV;REMOVE;<u>DCC adresa</u></code>
 * Požadavek na odstranění lokomotivy z databáze serveru.

### <code><u>oř</u>;HV;MOVE;<u>lok_addr</u>;<u>or_id</u></code>
 * Požadavek na přesun lokomotivy `lok_addr` to oblasti řízení `or_id`.

### <code><u>oř</u>;HV;LIST</code>
 * Požadavek na získání seznamu oblasti řízení v oblasti řízení `oř`.

### <code>-;HV;ASK;<u>addr</u></code>
 * Tázání se na existenci HV s adresou `addr`.
