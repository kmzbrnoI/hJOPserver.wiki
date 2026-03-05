# Odesílání zpráv mezi výpravčími skrze [panel server](panelServer)

## Server → klient

### <code><u>area</u>;MSG:<u>id odesílatele</u>;<u>zpráva</u>
 * Pro dopravnu `area` přišla zpráva `zpráva` od dopravny `id odesílatele`.

### <code><u>area</u>;MSG-ERR;<u>id příjemce</u>;<u>chyba</u></code>
 * Chybová odpověď na požadavek k odeslání zprávy.


## Klient → server

### <code><u>area</u>;MSG:<u>id příjemce</u>;<u>zpráva</u></code>
 * Odeslat zprávu doprvně `id příjemce` od dopravny `area`.
 * Zprávu `zpráva` je vhodné escapovat vložením textu do složených závorek `{}`.

