# Modelový čas [panel serveru](panelServer)

### Klient → server

#### <code>-;MOD-CAS;START</code>
#### <code>-;MOD-CAS;STOP</code>
#### <code>-;MOD-CAS;TIME;<u>čas</u>;<u>násobič</u>;/používán/</code>

### Server → klient

#### <code>-;MOD-CAS;<u>běží</u>;<u>násobič</u>;<u>čas</u>;/používán/</code>

## Formát hodnot
 * `běží` - logická hodnota `0` nebo `1`.
 * `čas` - ve formátu `H:mm:ss`
 * `násobič` - celé nebo desetinné číslo s nejvýše jedním desetinným místem
   za využití desetinné tečky.
 * `používán` - logická hodnota `0` nebo `1`. V případě nevyplnění se interpretuje
   jako `1`.