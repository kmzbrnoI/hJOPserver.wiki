# Potvrzovací sekvence & informační stránka [panel serveru](panelServer)

Server může kdykoliv vyzvat klienta o potvrzovací sekvenci nebo o zobrazení
informační stránky.

### Klient → server

#### <code>-;[PS/IS];<u>stav</u></code>
 * Ukončení potvrzovací sekvence / informační stránky na základě akce výpravčího:
   1. `stav` = 2: výpravčí potvrdil potvrzovací sekvenci.
   2. `stav` = 3: výpravčí zamítl potvrzovací sekvenci.
 * U informační stránky je výsledek vždy `2`.

### Server → klient

#### <code>-;[PS,IS];<u>název stanice</u>;<u>událost</u>;<i>odesílatelé</u>;<i>podmínky</i></code>
 * Požadavek na zobrazení potvrzovací sekvence / informační stránky.
 * Odesílatelé jsou v tomto formátu: <code><u>odesílatel 1</u>|<u>odesílatel 2</u>|...</code>.
 * Podmínky jsou ve formátu:
   <code>(<u>blok 1 jméno</u>|<u>blok 1 podmínka</u>)(...)...</code>.

#### <code>-;[PS,IS]-CLOSE;[<u>důvod</u>]</code>
 * Požadavek na ukončení potvrzovací sekvence / informační stránky.
