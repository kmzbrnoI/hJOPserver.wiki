# Potvrzovací sekvence [panel serveru](panelServer)

Server může kdykoliv vyzvat klienta o potvrzovací sekvenci.

### Klient → server

#### <code>-;PS;<u>stav</u></code>
 * Ukončení potvrzovací sekvence na základě akce klienta:
   1. `stav` = 2: dispečer potvrdil potvrzovací sekvenci.
   2. `stav` = 3: dispečer zamítl potvrzovací sekvenci.

### Server → klient
#### <code>-;PS;<u>název stanice</u>;<u>událost</u>;<i>odesílatelé</u>;<i>bloky v potvrzovací sekvenci</i></code>
 * Požadavek na zobrazení potvrzovací sekvence.
 * Odesílatelé jsou v tomto formátu: <code><u>odesílatel 1</u>|<u>odesílatel 2</u>|...</code>.
 * Bloky v potvrzovací sekvenci jsou ve formátu:
   <code>(<u>blok 1 jméno</u>|<u>blok 1 podmínka</u>)(...)...</code>.

#### <code>-;PS-CLOSE;[<u>důvod</u>]</code>
 * Požadavek na ukončení potvrzovací sekvence.

