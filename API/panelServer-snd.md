# Zvuky @ [panel server](panelServer)

panelServer protokol umožňuje serveru spustit vzdáleně na klientu zvuk. Toto
se typicky využívá například pro výzvy spojené s traťovými souhlasy.

## Server → klient

### <code>-;SND;PLAY;<u>code</u>;/<u>delay_ms</u>/</code>
 * Požadavek na přehrání zvuku s kóddem `code`
 * Pokud je vyplněn parametr `delay_ms`, tento zvuk se opakuje s periodou
   `delay_ms`. Pokud tento parametr není uveden, je zvuk přehrán jen jednou.

 * Kódy zvuků:
   ```
   _SND_TRAT_ZADOST = 4;
   _SND_PRETIZENI   = 7;
   _SND_POTVR_SEKV  = 8;
   _SND_ZPRAVA      = 9;
   _SND_CHYBA       = 10;
   ```

### <code>-;SND;STOP;<u>code</u></code>
 * Zrušení přehrávání zvuku s kódem `code`.

