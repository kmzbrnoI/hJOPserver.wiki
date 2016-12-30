# Editace hnacích vozidel skrze [panel server](panelServer)

## Server → klient

### <code><u>oř</u>;HV-LIST;[<u>HV1</u>][<u>HV2</u>]...</code>
 * Seznam hnacích vozidel v oblasti řízení `oř`.
 * Seznam je odeslán na základě požadavku od klienta.
 * `HVn` je řetězec ve formátu [plné specifikace hnacího vozidla](panelServer-hvspec).

## Klient → server

### <code><u>oř</u>;HV;ADD;<u>hnací vozidlo</u></code>
 * Požadavek na přidání hnacího vozidla do databáze serveru.
 * `hnací vozidlo` je řetězec ve formátu [specifikace hnacího vozidla](panelServer-hvspec).
   - Může být plná nebo základní specifikace.

### <code><u>oř</u>;HV;REMOVE;<u>DCC adresa</u></code>
 * Požadavek na odstranění lokomotivy z databáze serveru.

### <code><u>oř</u>;HV;EDIT;<u>specifikace hnacího vozidla</u></code>
 * Požadavek na úpravu hnacího vozidla.

### <code><u>oř</u>;HV-LIST</code>
 * Požadavek na získání seznamu oblasti řízení v oblasti řízení `oř`.

