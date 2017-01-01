# Osvětlení

## Server → klient

### <code><u>oř</u>;OSV;(<u>osv1code</u>;<u>osv1stav</u>)(...;...)...</code>
 * Informace o stavu osvětlení v oblasti řízení.

## Klient → server

### <code><u>oř</u>;OSV;SET;<u>osvCode</u>;<u>stav</u></code>
 * Požadavek na nastavení osvětlení s id `osvCode` do stavu `stav`.
 * Stav může být `0` nebo `1`.

### <code><u>oř</u>;OSV;GET</code>
 * Požadavek na získání stavu osvětlení v oblastí řízení `oř`.

