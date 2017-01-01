# Zprávy pro reliéf [panel serveru](panelServer)

## Klient → server

### <code>-;ESCAPE</code>
 * Dispečer stiskl klávesu ESCAPE.
 * Dispečer například zavřel menu,

### <code><u>oř</u>;NUZ;<u>stav</u></code>
 * Klient klikl na `NUZ>` nebo `NUZ<` v dopravní kanceláři.
 * `NUZ>` ⇔ stav = 1
 * `NUZ<` ⇔ stav = 0

### <code><u>oř</u>;GET-ALL</code>
 * Požadavek na získání stavu všech bloků v oblasti řízení `oř`.
 * Server odpoví spoustou zpráv `CHANGE`.

### <code><u>oř</u>;CLICK;block_id;button</code>
 * Dispečer klikl na blok `block_id` tlačítkem `button`.
   1. left mouse button = 0,
   2. middle mouse button = 1,
   3. right mouse button = 2,
   4. keyboard F2 = 3,
   5. keyboard F3 = 4.

### <code><u>oř</u>;AUTH;<u>opravneni</u>;<u>username</u>;<u>password</u></code>
 * Dispečer autorizuje přístup k  oblasti řízení `oř`.
 * `opravneni` může být:
   1. null = 0,
   2. read = 1,
   3. write = 2,
   4. superuser = 3.

### <code><u>oř</u>;LOK-MOVE-OR;<u>lok_addr</u>;<u>or_id</u></code>
 * Požadavek na přesun lokomotivy `lok_addr` to oblasti řízení `or_id`.

### <code>oř;DK-CLICK;[L,M,R]</code>
 * V módu odesílání kliknutí na dopravní kancelář bylo kliknuto na dopravní
   kancelář příslušným tlačítkem.

### <code>-;MAUS;[0,1]</code>
 * Panel ohlašuje, že má/nemá k dispozici navázané spojení s uLI-daemon
   připraveným přijímat lokomotivy.

## Server → klient

### <code>-;INFOMSG;<u>msg</u></code>
 * Server posílá dispečerovi krátkou notifikaci.

### <code>-;BOTTOMERR;<u>err</u>;<u>stanice</u>;<u>technologie</u></code>
 * Server posílá dispečerovi technologickou chybu.

### <code><u>oř</u>;AUTH;<u>rights</u>;<u>comment</u>;<u>username</u></code>
 * Server odpovídá na požadavek o autorizaci a přiděluje oprávnění `rights`.
 * Server navíc informuje klienta o uživatelském jméně přihlášeného uživatele.

### <code><u>oř</u>;CHANGE;<u>typ_blk</u>;<u>tech_blk_id</u>;<u>barva_popredi</u>;<u>barva_pozadi</u>;<u>blikani</u>;</code>
 * `typ_blk` = číslo podle typu bloku na serveru, následují data specifická pro
    konkrétní typ bloku:
    1. **úsek**; následuje:

       <code>konec_jc;ramecek_color;/souprava;barva_soupravy;sipkaLsipkaS/</code>
       Pokud je barva rámečku `-`, rámeček se nezobrazuje.

    2. **výhybka**; následuje:
       poloha (cislo odpovidajici poloze na serveru - [disabled = -5, none = -1, plus = 0, minus = 1, both = 2])
    3. **návěstidlo**; následuje:
       ab (false = 0, true = 1)
    4. **přejezd**; následuje:
       stav (otevreno = 0, vystraha = 1, uzavreno = 2, anulace = 3)
    5. **úvazka**; následuje:
       smer (-5 = disabled, 0 = bez smeru, 1 = zakladni, 2 = opacny); soupravy - cisla souprav oddelene carkou (pokid cislo zacina znakem $, ma byt barevne odliseno barvou - predpovidana souprava)
         prvni souprava je vzdy ta, ktere do trati prisla prvni
    6. **zámek**; následuje:
        zadne dalsi argumenty

### <code>oř;NUZ;stav</code>
                                                                   stav in [0, 1, 2] - jestli probiha NUZ na DK - fakticky rika, jeslti ma DK blikat
                                                                                  0 = zadne bloky v NUZ, neblikat
                                                                                  1 = bloky v NUZ, blikat, nabidnout NUZ>
                                                                                  2 = probiha NUZ, neblika, nabidnout NUZ<
### <code>;OR-LIST;(or1id,or1name)(or2id, ...</code>
                                          zaslani seznamu vsech oblasti rizeni

### <code>-;LOK;addr:FOUND;lok-string</code>
                                                   odpoved na existenci hnaciho vozidla s adresou addr

### <code>-;LOK;addr;NOT-FOUND</code>
### <code>oř;DK-CLICK;[0, 1]</code>
                                                            nastavuje, kam posilat info o kliku na DK, 0 = klientoi, 1 = na server

### <code>oř;RUC;addr;text</code>
                                                              informace o rucnim rizeni hnaciho vozdila addr; text se zobrazi jako string v panelu

### <code>oř;RUC-RM;addr</code>
                                                                smazani informace o rucnim rizeni hnaciho vozidla

### <code>oř;MAUS;[addr1|addr2|...]</code>
                                                     pozadavek na prevzeti lokomotiv addr1..addrn do rucniho rizeni multiMaus (uLI-daemon)


## Příkazy

* [Editace štítku, výluky](panelServer-stitvyl)
* [Potvrzovací sekvence](panelServer-ps)
* [Menu](panelServer-menu)
* [Modelový čas](panelServer-mc)
* [Posílání zpráv mezi panely](panelServer-msg)
* [Předávání lokomotiv do ručního řízení](panelserver-lokruc)
* [Osvětlení](panelServer-osv)
* [Přehrávání zvuků](panelServer-snd)
* [Editace souprav](panelServer-spr)
* [Význam funkci](panelServer-vyzn)
* [Upozornění při stavění jízdní cesty](panelServer-upo)
* [Měření času](panelServer-merc)
* [Zásobník povelů](panelServer-zas)
* [Editace hnacích vozidel](panelServer-hv)
