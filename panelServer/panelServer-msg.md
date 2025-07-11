# Odesílání zpráv mezi dispečery skrze [panel server](panelServer)

## Server → klient

### <code><u>oř</u>;MSG:<u>id odesílatele</u>;<u>zpráva</u>
 * Pro oblast řízení `oř` přišla zpráva `zpráva` od OŘ `id odesílatele`.

### <code><u>oř</u>;MSG-ERR;<u>id příjemce</u>;<u>chyba</u></code>
 * Chybová odpověď na požadavek k odeslání zprávy.


## Klient → server

### <code><u>oř</u>;MSG:<u>id příjemce</u>;<u>zpráva</u></code>
 * Odeslat zprávu oblasti řízení `id příjemce` od OŘ `oř`.
 * Zprávu `zpráva` je vhodné escapovat vložením textu do složených závorek `{}`.

