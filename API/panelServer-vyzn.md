# Významy funkcí @ [Panel server](panelServer)

## Server → klient

### <code>-;F-VYZN-LIST;<u>vyznam1</u>:<u>t</u>;<u>vyznam2</u>:<u>t</u>;...</code>
 * Odeslání seznamu významů funkcí.
 * `t` je typ funkce asociované s témto významem:
   - `P` permanent
   - `M` momentary

## Klient → server

### <code>-;F-VYZN-ADD;<u>vyznam1</u>:<u>t</u>;<u>vyznam2</u>:<u>t</u>;...</code>
 * Požadavek na přidání významu funkce.
 * `t` je typ funkce asociované s témto významem:
   - `P` permanent
   - `M` momentary

### <code>-;F-VYZN-GET</code>
 * Požadavek na získání významů funkcí.

