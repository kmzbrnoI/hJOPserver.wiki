# Automatic Control

Tento protokol slouží k připojení ovládacích systémů druhých stran. API
umožňuje rozšiřovat funkce hJOP libovolným způsobem. Klient udržuje se serverem
spojení přes *Panel Server* a získává data ze serveru pomocí REST API PT
serveru. Klient může měnit stav serveru pouze v případě, kdy dispečer povolí
jeho funkci.

Každý klient se hlásí ke konkrétnímu bloku `AC` na serveru identifikátorem
tohoto bloku a autorizačním tokenem. Stejný token používá pro přístup
k PT serveru.

## Server → klient

### <code>-;AC;<u>id</u>;CONTROL;[START,STOP,PAUSE,RESUME]</code>
 * Dispečer spustil/zastavit AC

### <code>-;AC;<u>id</u>;AUTH;[ok,nok,logout];/err\_code/,/err\_msg/</code>
 * Odpověď na požadavek o autorizaci klienta
 * `id` je ID AC.

### <code>-;AC;-;BLOCKS;CHANGE;<u>id</u></code>
 * Blok s id `id` změnil svůj stav.
 * Klient může zjistit nový stav pomocí PT serveru.

### <code>-;AC;-;BLOCKS;[REGISTER,UNREGISTER];<u>id</u>;[OK,ERR];/err_msg/</code>
 * Odpověd na požadavek o registraci/uvolnění bloku

### <code>-;AC;-;BLOCKS;LIST;{<u>id1</u>,<u>id2</u>,...}</code>
 * Odpověď na požadavek o zasílání seznamu registrovaných bloků


## Klient → server

### <code>-;AC;<u>id</u>;LOGIN;<u>access-token</u></code>
 * Požadavek na přihlášení k AC s id `id`.
 * `-;AC;AUTH` vždy přijde jako odpověď na tento požadavek.

### <code>-;AC;<u>id</u>;LOGOUT</code>
 * Informace o odhlášení klienta z AC s id `id`.
 * `-;AC;AUTH` vždy přijde jako odpověď na tento požadavek.
 * Zprávu není nutné zasílat při odpojení klienta.


### <code>-;AC;<u>id</u>;CONTROL;DONE</code>
 * AC `id` je hotov.
 * Klient chce zůstat připojený a chce dát dispečerovi najevo, že už skončil
   svou práci a je připraven na další.
 * AC se tímto dostává do režimu `STOP`.
 * Jako odpověď vždy přijde `-;AC;CONTROL;STOP`

### <code>-;AC;<u>id</u>;CONTROL;ERROR;<u>code</u>;<u>msg</u></code>
 * Klient informuje dispečera, že došlo k nějaké chybě.
 * AC zůstává ve stejném stavu.

### <code>-;AC;<u>id</u>;CONTROL;STATE;{<u>line1</u>,<u>line2</u>,...}</code>
 * Klient informuje dispečera o změně stavu AC.
 * Toto je stav, který může zobrazit dispečer při vyvolání volby `STAV?`.
 * Tuto zprávu lze zasílat, i když je AC neaktivní.
 * Server si pamatuje poslední obdržený stav a ten posílá na vyžádání dispečerovi.

 ### <code>-;AC;<u>id</u>;CONTROL;FG-COLOR;<u>color</u></code>
 * Klient žádá o změnu barvy symbolu AC na reliéfu na `color`.
 * Viz [specifikaci posílání barvy](panelServer-color).
 * Povolené barvy: red, green, blue, white, aqua (#00FFFF), yellow (#FFFF00),
   olive (#808000), teal (#008080).
 * Zakázané barvy: fuchsia, #A0A0A0, black.
 * Barvu je možné měnit, jen pokud je AC aktivní.
 * Výchozí barva je žlutá a je nastavena vždy při aktivaci AC.

### <code>-;AC;-;BLOCKS;[REGISTER,UNREGISTER];{<u>id1</u>,<u>id2</u>,...}</code>
 * Požadavek na zasílání/zrušení zasílání změn stavů blok s vyjmenovanými id

### <code>-;AC;-;BLOCKS;LIST</code>
 * Požadavek na zasílání seznamu registrovaných bloků
