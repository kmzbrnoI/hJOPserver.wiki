# Bloky

## Server → klient

### <code><u>area</u>;CHANGE;<u>typ_blk</u>;<u>tech_blk_id</u>;<u>barva_popredi</u>;<u>barva_pozadi</u>;<u>blikani</u>;</code>
 * `typ_blk` = číslo podle typu bloku na serveru, následují data specifická pro
    konkrétní typ bloku:
    1. **úsek**; následuje:

       <code>konec_jc;barva nebarvenych vetvi;{(nazev_vlaku;sipkaLsipkaS;
       barva_popredi_vlaku;barva_pozadi_vlaku;barva_ramecku;blik);(...);...}</code>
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

       <code>ab;okol_bg</code>
       `ab` je číslo `0` nebo `1`.
       `okol_bg` je barva okolního pozadí.

    4. **přejezd**; následuje:

       <code>stav</code>

        1. 0 = přejezd otevřen,
        2. 1 = přejezd ve výstraze,
        3. 2 = přejezd uzavřen,
        4. 3 = přejezd v anulaci.

    5. **úvazka**; následuje:

       <code>smer;{vlak1,vlak2,...,vlakn}</code>

       `smer`:

         1. -5 = disabled
         2. 0 = žádný směr
         3. 1 = základní směr
         4. 2 = opačný než základní směr

       Vlaky: první vlak v seznamu je vždy ten, který do trati vjel první.
       Formát vlaku (odděleno svislítkem):

        * Číslo vlaku.
        * Barva popředí čísla vlaku.
        * Barva pozadí čísla vlaku.
        * Čas odjezdu.
        * Barva času odjezdu.
        * Názvy vozidel vlaku oddělené svislítkem (|).
        * Jestli má číslo vlaku blikat.

       Příklad vlaku:
       ```
       501523|FFFFFF|000000|000000|05|FFFFFF|{Bardotka|Cmelak}|0
       ```

    6. **zámek**; nenásledují žádné další argumenty

    7. **součtová hláska**; následuje:

       <code>barva_levy;barva_pravy</code>

       `barva_levy` je barva levého symbolu vedle čísla koleje součtové hlásky,
       `barva_pravy` je pak barva pravého symbolu vedle čísla koleje součtové
       hlásky.


## Klient → server

### <code><u>area</u>;CLICK;button;/block_id/;/vlak_index/</code>
 * Výpravčí klikl tlačítkem `button` na blok `block_id`.
 * Posíláno i pokud výpravčí klikl mimo blok (na prázdné plátno).
 * `button`: `F1,F2,ESCAPE,ENTER`
 * Pokud je kliknuto na konkrétní vlak na úseku, je odeslán jeho index
   v pořadí od lichého po sudý směr.
 * Pokud je kliknuto na konkrétní vlak na úvazce, je odeslán jeho index
   v trati.

### <code><u>area</u>;GET-ALL</code>
 * Požadavek na získání stavu všech bloků v oblasti řízení `area`.
 * Server odpoví spoustou zpráv `CHANGE`.
