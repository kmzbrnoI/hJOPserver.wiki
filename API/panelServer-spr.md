# Soupravy @ panelServer

## Server -> klient

  or;SPR-NEW;
  or;SPR-EDIT;vlastosti soupravy dle definice zpravy v TSouprava
    (format: nazev;pocet_vozu;poznamka;smer_Lsmer_S;hnaci vozidla)              zobrazeni editacniho okna soupravu
  or;SPR-EDIT-ERR;err                                                           chyba pri ukladani supravy po editaci
  or;SPR-EDIT-ACK;                                                              editace soupravy probehla uspesne
-;SPR-LIST;(spr1)(spr2)(...)                                                  odeslani seznamu souprav ve vsech oblastech rizeni daneho panelu

## Klient -> server

  -;SPR-LIST;                                                                   pozadavek na zsikani seznamu souprav v mych oblastech rizeni
  -;SPR-REMOVE;spr_name                                                         pozadavek na smazani soupravy s cislem spr_name
    or;SPR-CHANGE;vlastosti soupravy dle definice zpravy v TSouprava
      (format: nazev;pocet_vozu;poznamka;smer_Lsmer_S;hnaci vozidla)            zmena soupravy
