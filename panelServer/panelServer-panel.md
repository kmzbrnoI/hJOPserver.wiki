# Zprávy pro reliéf [panel serveru](panelServer)

## Skupiny příkazů

* [Bloky](panelServer-blocks)
* [Editace štítku, výluky](panelServer-stitvyl)
* [Potvrzovací sekvence](panelServer-ps)
* [Menu](panelServer-menu)
* [Modelový čas](panelServer-mc)
* [Posílání zpráv mezi panely](panelServer-msg)
* [Předávání lokomotiv do ručního řízení](panelserver-lokruc)
* [Přehrávání zvuků](panelServer-snd)
* [Editace souprav](panelServer-spr)
* [Význam funkci](panelServer-vyzn)
* [Upozornění při stavění jízdní cesty](panelServer-upo)
* [Měření času](panelServer-merc)
* [Zásobník povelů](panelServer-zas)
* [Editace hnacích vozidel](panelServer-hv)
* [Spouštění staničního hlášení](panelServer-shp)
* [Zadávání odložení odjezdu](panelServer-oodj)

## Nezařazené příkazy klient → server

### <code><u>oř</u>;AUTH;<u>opravneni</u>;<u>username</u>;<u>password</u></code>
 * Dispečer autorizuje přístup k  oblasti řízení `oř`.
 * `opravneni` může být:
   1. null = 0,
   2. read = 1,
   3. write = 2,
   4. superuser = 3.

### <code>oř;DK-CLICK;[L,M,R]</code>
 * V módu odesílání kliknutí na dopravní kancelář bylo kliknuto na dopravní
   kancelář příslušným tlačítkem.

### <code>-;MAUS;[0,1]</code>
 * Panel ohlašuje, že má/nemá k dispozici navázané spojení s uLI-daemon
   připraveným přijímat lokomotivy.

### <code>-;PKEY;<u>key</u>;[0,1]</code>
 * Stisk/uvolnění klávesy
 * `key`: `space`


## Nezařazené příkazy server → klient

### <code>-;INFOMSG;<u>msg</u></code>
 * Server posílá dispečerovi krátkou notifikaci.

### <code>-;BOTTOMERR;<u>err</u>;<u>stanice</u>;<u>technologie</u></code>
 * Server posílá dispečerovi technologickou chybu.

### <code><u>oř</u>;AUTH;<u>rights</u>;<u>comment</u>;<u>username</u></code>
 * Server odpovídá na požadavek o autorizaci a přiděluje oprávnění `rights`.
 * Server navíc informuje klienta o uživatelském jméně přihlášeného uživatele.
 * `rights` může být:
   1. null = 0,
   2. read = 1,
   3. write = 2,
   4. superuser = 3.
   5. other = 4.
 * `other` znamená, že oblast řízení je řízena z jiného pracoviště. Server typicky
   asynchronně pošle `rights=read` poté, co se druhé pracoviště odhlásí.
 * Z pohledu přístupu je `other` stejné jako `read` - uživatel nemůže nic ovládat.

### <code><u>oř</u>;NUZ;<u>stav</u></code>
 * `stav`:
   1. 0 = žádné bloky v NUZ, DK nemá blikat,
   2. 1 = bloky v NUZ, blikat s DK, nabídnout možnost potvrdit NUZ,
   3. probíhá NUZ, nabídnout `NUZ<`.

### <code><u>oř</u>;DK-CLICK;[0,1]</code>
 * Nastavuje, kam poslat informace o kliku na symbol dopravní kanceláře.
 * 0 = klientovi, 1 = serveru

### <code><u>oř</u>;RUC;<u>addr</u>;<u>text</u></code>
 * Zobrazit HV s adresou `addr` jako ručně řízené.

### <code><u>oř</u>;RUC-RM;<u>addr</u></code>
 * Odstranit HV s adresou `addr` ze zobrazení ručně řízených.

### <code><u>oř</u>;MAUS;[<u>addr1</u>|<u>addr2</u>|...]</code>
 * Požadavek na převzetí lokomotiv `addr1`..`addrn` do ručního řízení pomocí
   multiMaus (uLI-daemon).

