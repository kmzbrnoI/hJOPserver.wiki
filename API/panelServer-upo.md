# Upozornění při stavění jízdních cest [panel serveru](panelServer)

## Formát jednoho upozornění

<code>(<u>radek1</u>)(<u>radek2</u>)(<u>radek3</u>)</code>

Formát `radekx`:
<code>[LRM]|fg|bg|text</code>

 * `LRM` je zarovnání,
 * `fg` je barva popředí řádku,
 * `bg` je barva pozadí řádku
 * a `text` je text na řádku.

Barvy na dalších řádcích nemusí byt vyplněné, pak přebírají tu barvu, jako
řádek předchozí.

## Klient → server

### <code>-;UPO;OK</code>
 * Dispečer schválil všechna upozornění.

### <code>-;UPO;ESC</code>
 * Dispečer neschválil některé z upozornění.

## Server → klient

### <code>-;UPO-CLOSE</code>
 * Server vyzývá panel k zavření upozornění.
 * Odesíláno například při timeoutu upozornění.

### <code>-;UPO;[<u>upo1</u>][<u>upo2</u>]...</code>
 * Zobrazit upozornění `upo1`..`upon`.

### <code>-;UPO-CRIT;[upo1][upo2]...</code>
 * Zobrazit kritická upozornění `upo1`..`upon`.
 * Kritické upozornění nelze překonat jen odkliknutím.

