# Obecné zprávy [panel serveru](panelServer)

## Handshake
### Klient → server
#### <code>-;HELLO;<u>verze</u>;/<u>jmeno_aplikace</u>/</code>
 * Handshake navazování komunikace od klienta k serveru.
 * Server odpovídá příkazem [`HELLO`](#-helloverze-1)
 * Klient posílá verzi protokolu, kterou implementuje.
 * Aktuální verze: `1.1`.
 * Doporučuje se, aby klient zaslal jméno aplikace, která se k serveru připojuje. Např. `hJOPpanel`, `hJOPdriver` atd.
   Toto jméno slouží k snazšímu rozlišení klientů v serveru.

### Server → klient
#### <code>-;HELLO;<u>verze</u></code>
 * Odpověď serveru na [handshake](#-helloverze).
 * Server posílá verzi protokolu, kterou implementuje.
 * Aktuální verze: `1.0`.


## DCC

Každý klient může zastavit DCC na celém kolejišti. Znovu spustit DCC může jen
ten klient, který jej zastavil. Stav DCC pro klienta může být

 1. `GO`: centrála generuje DCC do koleji
 1. `STOP`: centrála negeneruje DCC do koleji, klient může poslat `GO` a tím
    znovuzapnout DCC.
 1. `DISABLED`: centrála negeneruje DCC, klient ho nemůže zapnout.

Stav DCC je poslán každému klientu po úspěšném handshake.

### Klient → server
#### <code>-;DCC;GO</code>
 * Spustit DCC na kolejišti.
 * Prerekvizity: poslední stav DCC nesmí být `DISABLED`.
 * Server odpoví aktuálním stavem DCC.

#### <code>-;DCC;STOP</code>
 * Zastavit DCC na kolejišti.
 * Prerekvizity: poslední stav DCC musí být `GO`.
 * Server odpoví aktuálním stavem DCC.

#### <code>-;PONG;<u>id</u></code>
 * Odpověď na ping.
 * Pokud `id` nepřišlo, ani v této zprávě `id` není.

## Server → klient
#### <code>-;DCC;GO</code>
 * DCC v kolejišti bylo spuštěno.

#### <code>-;DCC;STOP</code>
 * DCC v kolejišti bylo zastaveno, klient má nárok na znovu spuštění.

#### <code>-;DCC;DISABLED</code>
 * DCC v kolejišti bylo zastaveno, klient nemá nárok na znovu spuštění.

## [Seznam oblastí řízení](panelServer-ors)

## Ping

#### <code>-;PING</code>

Kdokoliv může poslat příkaz `-;PING`, například za účelem otestování funkčnosti
TCP spojení. Na tento příkaz není nutné odpovídat (TCP protokol sám zajistí
potvrzení odpovědi).

#### <code>-;PING;REQ-RESP;<u>id</u></code>

 * Na tuto zprávu je třeba odpovědět `-;PONG;<u>id</u>`.
 * `id` je nepovinné.