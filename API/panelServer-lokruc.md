# Přebírání hnacích vozidel do ručního řízení skrze [panel server](panelServer)

hJOPserver poskytuje 2 možnosti převzetí lokomotivy do ručního řízení:

 1. Dispečer si vyžádá autorizační token pro konkrétní hnací vozidlo a token
    předá strojvůdci. Strojvůdce, který se prokáže platným tokenem, je připuštěn
    k řízneí hnacího vozidla. Token vždy náleží jednomu hnacímu vozidlu a má
    omezenou časovou platnost.
 2. Strojvůdce může zažádat přímo oblast řízení o lokomotivu. Dispečer mu pak
    přidělí lokomotivu.

## Server → klient

### <code><u>oř</u>;LOK-TOKEN;OK;[<u>addr</u>|<u>token</u>][<u>addr</u>|<u>token</u>]...<code>
 * Úspěšná odpověď serveru na žádost o vydání tokenů pro hnací vozidla.
 * Tato zpráva je zasílána ze serveru také při kliku na `RUČ loko` v menu úseku.

### <code><u>oř</u>;LOK-TOKEN;ERR;addr1|addr2...;<u>komentář</u></code>
 * Chybová odpověď na žádost o tokeny lokomotiv.

### <code><u>oř</u>;LOK-REQ;REQ;<u>username</u>;<u>firstname</u>;<u>lastname</u>;<u>comment</u></code
 * Žádost o přidělení hnacího vozidla od strojvůdce.

### <code><u>oř</u>;LOK-REQ;U-OK;[<u>hv1</u>][<u>hv2</u>]...</code>
 * Seznam hnacích vozidel v dotazovaném úseku.
 * Posíláno jako odpověď na žádost o seznam hnacích vozidel v daném úseku.

### <code><u>oř</u>;LOK-REQ;U-ERR;<u>chyba</u>
 * Seznam hnacích vozidel v dotazovaném úseku se nepodařilo získat.
 * Posíláno jako odpověď na žádost o seznam hnacích vozidel v daném úseku.

### <code><u>oř</u>;LOK-REQ;OK</code>
 * Seznam lokomotiv, o kterých dispečer prohlásil, že je přiděluje strojvůdci,
   byl schválen serverem a přidělen strojvůdci.
                                                                 seznam loko na rucni rizeni schvalen serverem
### <code><u>oř</u>;LOK-REQ;ERR;<u>chyba</u></code>
 * Seznam lokomotiv, o kterých dispečer prohlásil, že je přiděluje strojvůdci,
   byl zamítnut serverem, lokomotivy nebyly přiděleny strojvůdci.

### <code><u>oř</u>;LOK-REQ;CANCEL;</code>
 * Žádost o lokomotivy byla zrušena (buď strojvůdcem nebo serverem).


## Klient → server

### <code><u>oř</u>;LOK-REQ;PLEASE;<u>addr1</u>|<u>addr2</u>|...</code>
 * Žádost o vydání tokenů pro lokomotivy `addr1`..`addrn`.

### <code><u>oř</u>;LOK-REQ;U-PLEASE;<u>blok id</u>;/<u>spr_index</u>/
 * Žádost o zaslání seznamu hnacích vozidel na úseku `blok id`.
 * Pokud uživatel klikl na konkrétní soupravu na úseku, je možnost zaslat
   index této soupravy v poli `spr_index`. Index se počítá od nuly v lichém
   směru.

### <code><u>oř</u>;LOK-REQ;LOK;<u>addr1</u>|<u>addr2</u>|...</code>
 * Dispečer označil lokomotivy s adresami `addr1`..`addrn` k přidělení strojvůdci
   na základě jeho žádosti.

### <code><u>oř</u>;LOK-REQ;DENY</code>
 * Dispečer zamítá žádost strojvůdce.

