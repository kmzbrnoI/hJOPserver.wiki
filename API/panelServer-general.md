# Obecné zprávy [panel serveru](panelServer)

## Handshake
### Klient → server
#### <code>-;HELLO;<u>verze</u></code>
 * Handshake navazování komunikace od klienta k serveru.
 * Server odpovídá příkazem [`HELLO`](#-helloverze-1)
 * Klient posílá verzi protokolu, kterou implementuje.
 * Aktuální verze: `1.0`.

### Server → klient
#### <code>-;HELLO;<u>verze</u></code>
 * Odpověď serveru na [handshake](#-helloverze).
 * Server posílá verzi protokolu, kterou implementuje.
 * Aktuální verze: `1.0`.


## DCC

### Server → klient
### Klient → server

