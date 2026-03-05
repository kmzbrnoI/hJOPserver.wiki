# Vlaky @ [panelServer](panelServer)

## Server → klient

### <code><u>area</u>;SPR-NEW</code>
 * Požadavek na zobrazení formuláře pro vytvoření nového vlaku.

### <code><u>area</u>;SPR-EDIT;<i>specifikace vlaku</i></code>
 * Požadavek na zobrazení editačního formuláře vlaku.

### <code><u>area</u>;SPR-EDIT-ERR;<u>chyba</u></code>
 * Chybová odpověď na požadavek o uložení vlastností vlaku.

### <code><u>area</u>;SPR-EDIT-ACK</code>
 * Editace vlaku proběhla úspěšně.

### <code>-;SPR-LIST;(<i>spr1</i>)(<i>spr2</i>)(...)</code>
 * Seznam vlaků v oblastech řízení, které má panel autorizován alespoň pro
   čtení.
 * TODO: doplnit formát vlaku.


## Klient → server

### <code>-;SPR-LIST</code>
 * Požadavek na odeslání seznamu vlaků v dopravně, které má panel autorizován alespoň
   pro čtení.

### <code>-;SPR-REMOVE;<u>cislo_vlaku<u></code>
 * Požadavek na odstranění vlaku z kolejiště.

### <code><u>area</u>;SPR-CHANGE;<u>vlak</u></code>
 * Změna vlastností vlaku.
