PT server :: Modelový čas
=========================

## Endpointy

### GET /time

 * Endpoint vrací aktuální modelový čas.
 * Parametry: žádné.

```json
"used": boolean,
"started": boolean,
"speed": float,
"time": string hh:nn:ss
```

### PUT /time

 * Endpoint umožňuje nastavit modelový čas.
 * Odpovědí je nový stav modelového času.
 * Stav se mění posláním chtěného stavu v těle požadavku, formát je stejný jako u GET.
 * Není třeba uvést všechny položky, stačí pouze ty, které chcete změnit.

```json
"used": boolean,
"started": boolean,
"speed": float,
"time": string hh:nn:ss
```
