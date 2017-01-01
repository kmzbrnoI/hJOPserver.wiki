# Odpočet času [panel serveru](panelServer)

Server umožňuje zobrazovat odpočet času v panelu, toto se využívá například
pro odpočet rušení přivolávací návěsti.

## Server → klient

### <code>-;INFO-TIMER;<u>id</u>;<u>time_min</u>;<u>time_sec</u>;<u>message</u></code>
 * Zobrazit měření času na `time_min` minut a `time_sec` sekund.
 * `id` je unikátní číselné id tohoto měření v rámci klienta.
 * `message` je krátká zpráva u odpočtu.

### <code>-;INFO-TIMER-RM;<u>id</u></code>
 * Požadavek na odstranění odpočtu s id `id`.



# Měření času [panel serveru](panelServer)

Měření času je měření lokální pro oblast řízení.

## Server → klient
### <code><u>oř</u>;CAS;START;<u>id</u>;<u>delka_sec</u></code>
 * Přidat měření času do oblasti řízení `oř` s celočíselným unikátním id
   v rámci oblasti řízení `id` délky `delka_sec` (v sekundách).
 * `id` je unsigned int obvykle začínající nulou (ale není to nutné).

### <code><u>oř</u>;CAS;STOP;<u>id</u></code>
 * Zrušit měření času s id `id`.

