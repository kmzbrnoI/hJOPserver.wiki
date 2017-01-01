# Soupravy @ [panelServer](panelServer)

## Server → klient

### <code><u>oř</u>;SPR-NEW</code>
 * Požadavek na zobrazení formuláře pro vytvoření nové soupravy.

### <code><u>oř</u>;SPR-EDIT;<i>specifikace soupravy</i></code>
 * Požadavek na zobrazení editačního formuláře soupravy.
 * Formát soupravy:
   <code>cislo_soupravy;pocet_vozu;poznamka;smerLsmerS;{[{hv1}][{hv2}][]...}</code>

   - `smerLsmerS` je jeden z řetězců: `L`, `S`, `LS` značící povolený směr soupravy.

### <code><u>oř</u>;SPR-EDIT-ERR;<u>chyba</u></code>
 * Chybová odpověď na požadavek o uložení vlastností soupravy.

### <code>oř</code>;SPR-EDIT-ACK</code>
 * Editace soupravy proběhla úspěšně.

### <code>-;SPR-LIST;(<i>spr1</i>)(<i>spr2</i>)(...)</code>
 * Seznam souprav v oblastech řízení, které má panel autorizován alespoň pro
   čtení.
 * TODO: doplnit formát soupravy.


## Klient → server

### <code>-;SPR-LIST</code>
 * Požadavek na odeslání seznamu souprav v OŘ, které má panel autorizován alespoň
   pro čtení.

### <code>-;SPR-REMOVE;<u>cislo_soupravy<u></code>
 * Požadavek na odstranění soupravy z kolejiště.

### <code><u>oř</u>;SPR-CHANGE;<u>souprava</u></code>
 * Změna vlastností soupravy.
