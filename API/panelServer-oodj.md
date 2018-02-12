# Odložení odjezdu vlaku [panel serveru](panelServer)

Server může kdykoliv vyzvat klienta o editaci odložení odjezdu vlaku. Klient
nechá uživatele zadávat data a odešle zadaná data na server.

### Klient → server

#### <code>-;PODJ;<u>absolutní čas</u>;<u>relativní čas</u></code>
 * Odeslání výsledku dialogu, do které uživatel zadal časy.
 * Obsolutní čas je ve fomátu `hodiny:minuty:sekundy`.
 * Relativní čas je ve formátu `minuty:sekundy`.
 * Nezadaný čas je odeslán jako prázdný string.

### Server → klient

#### <code>-;PODJ;<u>absolutní čas</u>;<u>relativní čas</u></code>
 * Požadavek na zobrazení dialogu editace odložení odjezdu vlaku.
 * Obsolutní čas je ve fomátu `hodiny:minuty:sekundy`.
 * Relativní čas je ve formátu `minuty:sekundy`.
 * Pokud není čas zadán, je příslušné pole nevyplněné.
