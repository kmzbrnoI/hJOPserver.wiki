# Zásobník [Panel serveru](panelServer)

## Klient → server

### <code><u>oř</u>;ZAS;VZ</code>
 * Dispečer přepnul na volbu do zásobníku.

### <code><u>oř</u>;ZAS;PV</code>
 * Dispečer přepnul na přímou volbu.

### <code><u>oř</u>;ZAS;EZ;[01]</code>
 * Dispečer přepíná editaci zásobníku.

### <code><u>oř</u>;ZAS;RM;<u>id</u></code>
 * Dispečer maže příkaz s id `id` ze zásobníku.

### <code><u>oř</u>;ZAS;UPO</code>
 * Dispečer klikl na UPO u zásobníku povelů.

### <code><u>oř</u>;ZAS;SWITCH;<u>id_from</u>;<u>id_to</u></code>
 * Dispečer žádá o změnu pozice JC s id `id_from` na pozici před JC `id_to`.
 * Pokud je třeba JC přesunout na konec seznamu, `id_to` = `END`

## Server → klient

### <code><u>oř</u>;ZAS;VZ</code>
 * Stanice mění volbu na volbu do zásobníku.

### <code><u>oř</u>;ZAS;PV</code>
 * Stanice mění volbu na přímou volbu.

### <code><u>oř</u>;ZAS;LIST;<u>first-enabled[0,1]</u>;(<u>id1</u>|<u>name1</u>)(<u>id2</u>|<u>name2</u>)...</code>
 * Server posílá seznam jízdních cest v zásobníku.

### <code><u>oř</u>;ZAS;FIRST;<u>first-enabled[0,1]</u></code>
 * Server informuje klienta o tom, jestli je možno první jízdní cestu v zásobníku
   odstranit.

### <code><u>oř</u>;ZAS;INDEX;<u>index</u></code>
 * Server informuje oblast řízení o id jejího zásobníku.
 * Typicky je posíláno po autorizaci OŘ.

### <code><u>oř</u>;ZAS;RM;<u>id</u></code>
 * Povel s id `id` byl smazán ze zásobníku.

### <code><u>oř</u>;ZAS;ADD;<u>id</u>|<u>name</u></code>
 * Povel s id `id` a textem `name` byl přidán do zásobníku.

### <code><u>oř</u>;ZAS;HINT;<u>hint</u></code>
 * Změna důvodu neprovedení povelu u zásobníku.

### <code><u>oř</u>;ZAS;UPO;[0,1]</code>
 * Je možné na UPO kliknout.

