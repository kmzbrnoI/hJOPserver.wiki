# Komunikace Panel serveru s Graficko-technologickou nadstavbou (GTN)

Klient Panel serveru se může registrovat jako GTN klient.
Registrovaný GTN klient dostává zprávy o průjezdech vlaků okolo návěstidel.

## Klient → server

### <code>-;GTN;REGISTER</code>
 * Klient se chce k serveru registrovat jako GTN klient.

### <code>-;GTN;UNREGISTER</code>
 * Klient se chce odregistrovat jako GTN klient.

## Server → klient

### <code>-;GTN;REGISTER;ok</code>
 * hJOPserver potvrzuje registraci klienta jako GTN klienta.

### <code>-;GTN;UNREGISTER;ok</code>
 * hJOPserver potvrzuje deregistraci klienta jako GTN klienta.

### Zastaralé: <code><u>area</u>;GTN;TRAINPASS;<u>signalId</u>;<u>signalName</u>;<u>trainNum</u>;<u>lastTrackId</u></code>
 * Server informuje GTN o průjezdu vlaku <u>trainNum</u> okolo návěstidla dovolujícího jízdu vlaku
   <u>signalId</u> (<u>signalName</u>) do koncového úseku <u>lastTrackId</u> v dopravně <u>area</u>.

### <code><u>area</u>;GTN;TRAINENTER;<u>trainNum</u></code>
 * hJOPserver informuje GTN o průjezdu vlaku <u>trainNum</u> okolo vjezdového návěstidla
   dopravny <u>area</u>.

### <code><u>area</u>;GTN;TRAINLEAVE;<u>trainNum</u>;<u>toArea</u></code>
 * hJOPserver informuje GTN o průjezdu vlaku <u>trainNum</u> okolo odjezdového návěstidla
   dopravny <u>area</u> do trati směr dopravna <u>toArea</u>.
