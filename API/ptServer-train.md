# PT server :: Soupravy

## Endpointy

### GET /trains
 * Endpoint vrací všechny jízdní cesty.
 * Parametry: žádné

### GET /trains/id
 * Endpoint vrací soupravu `id`.
 * Parametry: žádné

### GET /trains/id/podj/blokid
 * Endpoint vrací předvídaný odjezd soupravy `id` na bloku `blokid`.
 * Parametry: žádné

### PUT /trains/id/podj/blokid
 * Požadavek o přidání/změně/smazání předvídaného odjezdu vlaku `id` na bloku
   `blokid`.
 * Odpovědí je předvídaný odjezd.
 * Parametry: PODJ jako v GET odpovědi.
 * Blok musí být úsek a měl by být staniční kolej.