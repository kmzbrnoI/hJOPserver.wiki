# Zprávy pro reliéf [panel serveru](panelServer)

## Skupiny příkazů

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
* [Spouštění staničního hlášení](panelServer-shp)
* [Zadávání odložení odjezdu](panelServer-oodj)

## Nezařazené příkazy klient → server

### <code><u>oř</u>;NUZ;<u>stav</u></code>
 * Klient klikl na `NUZ>` nebo `NUZ<` v dopravní kanceláři.
 * `NUZ>` ⇔ stav = 1
 * `NUZ<` ⇔ stav = 0

### <code><u>oř</u>;GET-ALL</code>
 * Požadavek na získání stavu všech bloků v oblasti řízení `oř`.
 * Server odpoví spoustou zpráv `CHANGE`.

### <code><u>oř</u>;CLICK;button;/block_id/;/souprava_index/</code>
 * Dispečer klikl tlačítkem `button` na blok `block_id`.
 * Posíláno i pokud dispečer klikl mimo blok (na prázdné plátno).
 * `button`: `F1,F2,ESCAPE,ENTER`
 * Pokud je kliknuto na konkrétní soupravu na úseku, je odeslán její index
   v pořadí od lichého po sudý směr.
 * Pokud je kliknuto na konkrétní soupravu na úvazce, je odeslán její index
   v trati.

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


## Nezařazené příkazy server → klient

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

       <code>konec_jc;barva nebarvenych vetvi;{(nazev_soupravy;sipkaLsipkaS;
       barva_popredi_soupravy;barva_pozadi_soupravy;barva_ramecku);(...);...}</code>
       Pokud je barva rámečku `-`, rámeček se nezobrazuje.

    2. **výhybka**; následuje:

       <code>poloha</code>
       Poloha je číslo odpovídající poloze výhybky na serveru:

        1. -5 = disabled
        2. -1 = none
        3. 0 = plus
        4. 1 = minus
        5. 2 = both

    3. **návěstidlo**; následuje:

       <code>ab</code>
       `ab` je číslo `0` nebo `1`.

    4. **přejezd**; následuje:

       <code>stav</code>

        1. 0 = přejezd otevřen,
        2. 1 = přejezd ve výstraze,
        3. 2 = přejezd uzavřen,
        4. 3 = přejezd v anulaci.

    5. **úvazka**; následuje:

       <code>smer;soupravy</code>

       `smer`:

         1. -5 = disabled
         2. 0 = žádný směr
         3. 1 = základní směr
         4. 2 = opačný než základní směr

       `soupravy`: čísla souprav oddělená čárkou. Pokud číslo soupavy začíná
       znakem `$`, má být číslo barevně odlišeno od ostatních (význam:
       předpovídaná souprava). První souprava je vždy ta, která do trati přišla
       první. Za číslem soupravy následuje čas odjezdu. Pokud čas není definován,
       je pole prázdné. Pokud čas odjezdu začíná znakem `$`, jedná se o zvýrazněný
       (předpovídaný) čas odjezdu. Za časem mohou následovat názvy hnacích vozidel.

       Příklad souprav:
       ```
       501523|05|Bardotka|Cmelak,$5125|$32|Ventilovka
       ```

    6. **zámek**; nenásledují žádné další argumenty

    7. **součtová hláska**; následuje:

       <code>barva_levy;barva_pravy</code>

       `barva_levy` je barva levého symbolu vedle čísla koleje součtové hlásky,
       `barva_pravy` je pak barva pravého symbolu vedle čísla koleje součtové
       hlásky.

### <code><u>oř</u>;NUZ;<u>stav</u></code>
 * `stav`:
   1. 0 = žádné bloky v NUZ, DK nemá blikat,
   2. 1 = bloky v NUZ, blikat s DK, nabídnout možnost potvrdit NUZ,
   3. probíhá NUZ, nabídnout `NUZ<`.

### <code>-;LOK;addr:FOUND;<i>základní specifikace hv</i></code>
 * Odpověď na dotaz o existenci HV na kolejišti.

### <code>-;LOK;addr;NOT-FOUND</code>

### <code><u>oř</u>;DK-CLICK;[0,1]</code>
 * Nastavuje kam post informace o kliku na symbol dopravní kanceláře.
 * 0 = klientovi, 1 = serveru

### <code><u>oř</u>;RUC;<u>addr</u>;<u>text</u></code>
 * Informace o ručním řízení HV `addr`.

### <code><u>oř</u>;RUC-RM;<u>addr</u></code>

### <code><u>oř</u>;MAUS;[<u>addr1</u>|<u>addr2</u>|...]</code>
 * Požadavek na převzetí lokomotiv `addr1`..`addrn` do ručního řízení pomocí
   multiMaus (uLI-daemon).

