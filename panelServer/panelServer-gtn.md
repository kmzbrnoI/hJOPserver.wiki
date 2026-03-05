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
 * Server potvrzuje registraci klienta jako GTN klienta.

### <code>-;GTN;UNREGISTER;ok</code>
 * Server potvrzuje deregistraci klienta jako GTN klienta.

### <code><u>area</u>;GTN;TRAINPASS;<u>signalId</u>;<u>signalName</u>;<u>trainNum</u>;<u>lastTrackId</u></code>
 * Server informuje GTN klienta o průjezdu vlaku <u>trainNum</u> okolo návěstidla dovolujícího jízdu vlaku
   <u>signalId</u> (<u>signalName</u>) do koncového úseku <u>lastTrackId</u> v dopravně <u>area</u>.
