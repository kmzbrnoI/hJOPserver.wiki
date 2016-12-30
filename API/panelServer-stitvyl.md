# Editace štítku a výluky [panelServeru](panelServer-panel)

Server může kdykoliv vyzvat klienta o editaci štítku či výluky. Klient by měl
uživateli nabídnout editační řádek štítku/výluky.

Když klient nechce editovat štítek/výluku, panel pošle (TODO opravdu???) `ESCAPE`.

### Klient → server

#### <code>-;STIT;<u>štítek</u></code>
 * Klient nastavil štítek na text `štítek`
 * Prerekvizity: klientovi musel přijít požadavek na editaci štítku od serveru.

#### <code>-;VYL;<u>výluka</u></code>
 * Klient nastavil výluku na text `výluka`
 * Prerekvizity: klientovi musel přijít požadavek na editaci výluky od serveru.

### Server → klient
#### <code>-;STIT;<u>jméno bloku</u>;<u>štítek</u></code>
 * Požadavek na editaci štítku bloku s názvem `jméno bloku`.

#### <code>-;VYL;<u>jméno bloku</u>;<u>výluka</u></code>
 * Požadavek na editaci výluky bloku s názvem `jméno bloku`.
