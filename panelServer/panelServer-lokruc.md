# Přebírání vozidel do ručního řízení skrze [panel server](panelServer)

hJOPserver poskytuje 2 možnosti převzetí vozidel do ručního řízení:

 1. Výpravčí si vyžádá autorizační token pro konkrétní vozidlo a token
    předá strojvůdci. Strojvůdce, který se prokáže platným tokenem, je připuštěn
    k řízení vozidla. Token vždy náleží jednomu vozidlu a má
    omezenou časovou platnost.
 2. Strojvůdce může zažádat přímo dopravnu o vozidlo. Výpravčí mu pak
    přidělí vozidlo.

## Server → klient

### <code><u>area</u>;LOK-TOKEN;OK;[<u>addr</u>|<u>token</u>][<u>addr</u>|<u>token</u>]...<code>
 * Úspěšná odpověď serveru na žádost o vydání tokenů pro vozidla.
 * Tato zpráva je zasílána ze serveru také při kliku na `RUČ loko` v menu úseku.

### <code><u>area</u>;LOK-TOKEN;ERR;addr1|addr2...;<u>komentář</u></code>
 * Chybová odpověď na žádost o tokeny vozidel.

### <code><u>area</u>;LOK-REQ;REQ;<u>username</u>;<u>firstname</u>;<u>lastname</u>;<u>comment</u></code>
 * Žádost o přidělení vozidla od strojvůdce.

### <code><u>area</u>;LOK-REQ;U-OK;[<u>hv1</u>][<u>hv2</u>]...</code>
 * Seznam vozidel v dotazovaném úseku.
 * Posíláno jako odpověď na žádost o seznam vozidel v daném úseku.

### <code><u>area</u>;LOK-REQ;U-ERR;<u>chyba</u>
 * Seznam vozidel v dotazovaném úseku se nepodařilo získat.
 * Posíláno jako odpověď na žádost o seznam vozidel v daném úseku.

### <code><u>area</u>;LOK-REQ;OK</code>
 * Seznam vozidel, o kterých výpravčí prohlásil, že je přiděluje strojvůdci,
   byl schválen serverem a přidělen strojvůdci.

### <code><u>area</u>;LOK-REQ;ERR;<u>chyba</u></code>
 * Seznam vozidel, o kterých výpravčí prohlásil, že je přiděluje strojvůdci,
   byl zamítnut serverem, vozidla nebyly přiděleny strojvůdci.

### <code><u>area</u>;LOK-REQ;CANCEL;</code>
 * Žádost o vozidla byla zrušena (buď strojvůdcem nebo serverem).


## Klient → server

### <code><u>area</u>;LOK-REQ;PLEASE;<u>addr1</u>|<u>addr2</u>|...</code>
 * Žádost o vydání tokenů pro vozidla `addr1`..`addrn`.

### <code><u>area</u>;LOK-REQ;U-PLEASE;<u>blok id</u>;/<u>spr_index</u>/
 * Žádost o zaslání seznamu vozidel na úseku `blok id`.
 * Pokud uživatel klikl na konkrétní soupravu na úseku, je možnost zaslat
   index této soupravy v poli `spr_index`. Index se počítá od nuly v lichém
   směru.

### <code><u>area</u>;LOK-REQ;LOK;<u>addr1</u>|<u>addr2</u>|...</code>
 * Výpravčí označil vozidla s adresami `addr1`..`addrn` k přidělení strojvůdci
   na základě jeho žádosti.

### <code><u>area</u>;LOK-REQ;DENY</code>
 * Výpravčí zamítá žádost strojvůdce.

