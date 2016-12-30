# Zasobnik panel server

## Klient -> server

  or;ZAS;VZ                                                                     volba do zasobniku
  or;ZAS;PV                                                                     prima volba
  or;ZAS;EZ;[0,1]                                                               zapnuti/vypnuti editace zasobniku
  or;ZAS;RM;id                                                                  smazani jizdni cesty [id] ze zasobniku
  or;ZAS;UPO                                                                    uzivatel klikl na UPO v zasobniku

## Server -> klient

  or;ZAS;VZ                                                                     volba do zasobniku
  or;ZAS;PV                                                                     prima volba
  or;ZAS;LIST;first-enabled[0,1];(id1|name1)(id2|name2) ...                     seznam jizdnich cest v zasobniku
  or;ZAS;FIRST;first-enabled[0,1]                                               jestli je mozno prvni prvek mazat
  or;ZAS;INDEX;index                                                            oznameni indexu zasobniku
  or;ZAS;RM;id                                                                  smazani cesty [id] ze zasobniku
  or;ZAS;ADD;id|name                                                            pridani cesty [id, name] do zasobniku
  or;ZAS;RM;id                                                                  oznameni o smazani cesty ze zasobniku
  or;ZAS;HINT;hint                                                              zmena informacni zpravy vedle zasobniku
  or;ZAS;UPO;[0,1]                                                              1 pokud je UPO klikaci, 0 pokud ne

