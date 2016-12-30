# UPO panel serveru

## Klient to server

-;UPO;OK        vsechna upozorneni schvalena
-;UPO;ESC       upozorneni neschvalena

## Server to klient

-;UPO-CLOSE;                  zavrit upozorneni
-;UPO;[item1][item2]          otevrit upozorneni
-;UPO-CRIT;[item1][item2]     kriticke upozorneni - nelze porkacovat dale
       format [item_x]:
          (radek1)(radek2)(radek3)                                                LRM je zarovnani, fg je barva popredi radku, bg je barva pozadi radku a text je text na radku
        radek_x: [L,R,M]|fg|bg|text                                               barvy na dalsich radcich nemusi byt vyplnene, pak prebiraji tu barvu, jako radek predchozi
