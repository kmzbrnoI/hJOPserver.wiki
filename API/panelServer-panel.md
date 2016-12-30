# Zprávy pro reliéf [panel serveru](panelServer)

## Klient → server

  -;ESCAPE;                                                                     stisknuti tlacitka ESC
  or;NUZ;stav                                                                   1 = zapnout NUZ, 0 = vypnout NUZ
  or;GET-ALL;                                                                   pozadavek na zjisteni stavu vsech bloku v prislusne OR
  or;CLICK;block_id;button                                                      klik na blok na panelu
  or;AUTH;opravneni;username;password                                           pozadavek o autorizaci
  or;LOK-MOVE-OR;lok_addr;or_id                                                 presun soupravy do jine oblasti rizeni



  or;DK-CLICK;[L,M,R]                                                           klik na dopravni kancelar prislusnym tlacitkem mysi

  -;MAUS;[0/1]                                                                  k panelu je/neni pripojen uLI-daemon pripraveny prijimat adresy

## Server → klient

  -;INFOMSG;msg                                                                 zobrazeni notifikace pro dispecera
  -;BOTTOMERR;err;stanice;technologie                                           zobrazeni technologicke chyby
  or;AUTH;rights;comment;username                                               odpoved na pozadavek o autorizaci

  or;CAS;START;id;delka_sekundy;                                                pridani mereni casu, id je vzdy unikatni unsigned int, ktery obvykle zacina od 0
  or;CAS;STOP;id;                                                               smazani mereni casu
  or;CHANGE;typ_blk;tech_blk_id;barva_popredi;barva_pozadi;blikani;dalsi argumenty u konkretnich typu bloku:
    typ_blk = cislo podle typu bloku na serveru
      usek : konec_jc;ramecek_color;[souprava;barva_soupravy;sipkaLsipkaS] -  posledni 3 argumenty jsou nepovinne, pokud je ramecek_color string '-', ramecek se nezobrazuje
      vyhybka : poloha (cislo odpovidajici poloze na serveru - [disabled = -5, none = -1, plus = 0, minus = 1, both = 2])
      navestidlo: ab (false = 0, true = 1)
      prejezd: stav (otevreno = 0, vystraha = 1, uzavreno = 2, anulace = 3)
      uvazka: smer (-5 = disabled, 0 = bez smeru, 1 = zakladni, 2 = opacny); soupravy - cisla souprav oddelene carkou (pokid cislo zacina znakem $, ma byt barevne odliseno barvou - predpovidana souprava)
         prvni souprava je vzdy ta, ktere do trati prisla prvni
      zamek: zadne dalsi argumenty
  or;NUZ;stav                                                                   stav in [0, 1, 2] - jestli probiha NUZ na DK - fakticky rika, jeslti ma DK blikat
                                                                                  0 = zadne bloky v NUZ, neblikat
                                                                                  1 = bloky v NUZ, blikat, nabidnout NUZ>
                                                                                  2 = probiha NUZ, neblika, nabidnout NUZ<
  -;OR-LIST;(or1id,or1name)(or2id, ...                                          zaslani seznamu vsech oblasti rizeni
  -;LOK;addr:FOUND;lok-string                                                   odpoved na existenci hnaciho vozidla s adresou addr
  -;LOK;addr;NOT-FOUND
  or;DK-CLICK;[0, 1]                                                            nastavuje, kam posilat info o kliku na DK, 0 = klientoi, 1 = na server
  or;RUC;addr;text                                                              informace o rucnim rizeni hnaciho vozdila addr; text se zobrazi jako string v panelu
  or;RUC-RM;addr                                                                smazani informace o rucnim rizeni hnaciho vozidla

  or;MAUS;[addr1|addr2|...]                                                     pozadavek na prevzeti lokomotiv addr1..addrn do rucniho rizeni multiMaus (uLI-daemon)


## Příkazy

* [Autentizace OŘ]()
* [Editace štítku, výluky](panelServer-stitvyl)
* [Potvrzovací sekvence](panelServer-ps)
* [Menu](panelServer-menu)
* [Modelový čas](panelServer-mc)
* [Předávání lokomotiv do ručního řízení](panelserver-lokruc)
* [Chybové zprávy]()
* [Upozornění při stavění jízdní cesty]()
* [Měření času]()
* [Seznam souprav]()
* [Stav bloků]()
* [NUZ dopravní kanceláře]()
* [Informační zpráva do panelu]()
* [Tokeny pro řízení lokomotiv]()
* [Zásobník povelů]()
* [Seznam RUČ]()
* [Editace hnacích vozidel](panelServer-hv)
