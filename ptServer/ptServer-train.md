PT server :: Vlaky
==================

## Endpointy

### GET /trains
 * Vrací všechny vlaky.
 * Parametry: žádné.

### GET /trains/{num}
 * Vrací vlak jména (čísla) `num`.
 * Parametry: žádné.

### PUT /trains/{num}
 * Požadavek na změnu vlaku jména (čísla) `num`.
 * V požadavku nemusí být všechny parametry vlaku.
 * Musí být vyplněno: `name`.
 * Endpoint vrací plnou specifikaci upraveného vlaku (stejně jako GET).
   - Vozidla vlaku nemusí být vrácena upravená, jejich úprava chvíli trvá
     (je možné se po cca 1-3 s dotázat GET).

### POST /trains/{num}
 * Vytvořit nový vlak jména (čísla) `num`
 * V požadavku je možné zadat všechny parametry vlaku, nezadané parametry jsou
   nahrazeny výchozími hodnotami.
 * Speciální položka: `createPos` = index pozice, kam vlak na koleji umístit
   (default 0 = před všechny stávající vlaky = nejblíže začátku trati).
 * Endpoint vrací plnou specifikaci nového vlaku (stejně jako GET).

### DELETE /trains/{num}
 * Smazat vlak jména (čísla) `num`.
 * Tělo požadavku: `{}`.

### GET /trains/{num}/podj/{blokid}
 * Endpoint vrací předvídaný odjezd vlaku jména (čísla) `num` na bloku `blokid`.
 * Parametry: žádné

### PUT /trains/{num}/podj/{blokid}
 * Požadavek na přidání/změnu/smazání předvídaného odjezdu vlaku jména (čísla) `num` na bloku
   `blokid`.
 * Odpovědí je předvídaný odjezd.
 * Parametry: PODJ jako v GET odpovědi.
 * Blok musí být úsek a měl by být staniční kolej.
