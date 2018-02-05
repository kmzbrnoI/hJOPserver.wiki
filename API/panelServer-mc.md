# Modelový čas [panel serveru](panelServer)

### Klient → server

#### <code>-;MOD-CAS;START</code>
#### <code>-;MOD-CAS;STOP</code>
#### <code>-;MOD-CAS;TIME;<u>čas</u>;<u>násobič</u>;/používán/</code>
 * Násobič může být celé nebo desetinné číslo s nejvýše jedním desetinným místem
   za využití desetinné tečky.
 * `používán` je hodnota `0` nebo `1`. V případě nevyplnění se interpretuje
   jako `1`.

### Server → klient

#### <code>-;MOD-CAS;<u>běží</u>;<u>násobič</u>;<u>čas</u>;/používán/</code>
 * `používán` je hodnota `0` nebo `1`. V případě nevyplnění se interpretuje
   jako `1`.
