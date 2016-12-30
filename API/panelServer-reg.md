# Regulator

## Klient -> server

  -;LOK;G;AUTH;username;passwd                                                  pozadavek na autorizaci uzivatele regulatoru
  -;LOK;G:PLEASE;or_id;comment                                                  pozadavek na rizeni loko z dane oblasti rizeni
  -;LOK;G:CANCEL;                                                               zruseni pozadavku o loko
  -:LOK;addr;PLEASE;token                                                       zadost o rizeni konkretni lokomotivy; token neni potreba pripojovat v pripade, kdy loko uz mame autorizovane a bylo nam ukradeno napriklad mysi
  -;LOK;addr;RELEASE                                                            uvolneni lokomotivy z rizeni regulatoru
  -;LOK;addr;SP;sp_km/h                                                         nastaveni rychlosti lokomotivy
  -;LOK;addr;SPD;sp_km/h;dir ()                                                 nastaveni rychlosti a smeru lokomotivy
  -;LOK;addr;D;dir ()                                                           nastaveni smeru lokomotivy
  -;LOK;addr;F;F_left-F_right;states                                            nastaveni funkci lokomotivy
                                                                                  napr.; or;LOK;F;0-4;00010 nastavi F3 a ostatni F vypne
  -;LOK;addr;STOP;                                                              nouzove zastaveni
  -;LOK;addr;TOTAL;[0,1]                                                        nastaveni totalniho rizeni hnaciho vozidla
  -;LOK;addr:ASK                                                                tazani se na existenci HV s adresou \addr; pokud existuje, chci o nem vedet data


## Server -> klient

  -;LOK;G:PLEASE-RESP;[ok, err];info                                            odpoved na zadost o lokomotivu z reliefu; v info je pripadna chybova zprava
  -;LOK;G;AUTH;[ok,not,total];info                                              navratove hlaseni o autorizaci
  -;LOK;addr;AUTH;[ok,not,stolen,release];info;hv_data                          odpoved na pozadavek o autorizaci rizeni hnaciho vozidla (odesilano take jako informace o zruseni ovladani hnacicho vozidla)
                                                                                  info je string
                                                                                  hv_data jsou pripojovana k prikazu v pripade, ze doslo uspesne k autorizaci; jedna se o PanelString hnaciho vozdila obsahujici vsechny informace
  -;LOK;addr;F;F_left-F_right;states                                            informace o stavu funkci lokomotivy
                                                                                  napr.; or;LOK;0-4;00010 informuje, ze je zaple F3 a F0, F1, F2 a F4 jsou vyple
  -;LOK;addr;SPD;sp_km/h;sp_stupne;dir                                          informace o zmene rychlosti (ci smeru) lokomotivy
  -;LOK;addr;RESP;[ok, err];info;speed_kmph                                     odpoved na prikaz;  speed_kmph je nepovinny argument; info zpravidla obsahuje rozepsani chyby, pokud je odpoved "ok", info je prazdne
  -;LOK;addr;TOTAL;[0,1]                                                        zmena rucniho rizeni lokomotivy

