# Rucni loko panel server

## Server -> klient

  or;LOK-TOKEN;OK;[addr|token][addr|token]                                      odpovìï na ádost o token, je posílano také pøi RUÈ loko
  or;LOK-TOKEN;ERR;addr1|addr2...;comment                                                      chybova odpoved na zadost o token
  or;LOK-REQ;REQ;username;firstname;lastname;comment                            pozadavek na prevzeti loko na rucni rizeni
  or;LOK-REQ;U-OK;[hv1][hv2]...                                                 seznamu hnacich vozidel v danem useku
  or;LOK-REQ;U-ERR;info                                                         chyba odpoved na pozadavek na seznam loko v danem useku
  or;LOK-REQ;OK                                                                 seznam loko na rucni rizeni schvalen serverem
  or;LOK-REQ;ERR;comment                                                        seznam loko na rucni rizeni odmitnut serverem
  or;LOK-REQ;CANCEL;                                                            zruseni pozadavku na prevzeti loko na rucni rizeni

## Klient -> server

  or;LOK-REQ;PLEASE;addr1|addr2|...                                             zadost o vydani tokenu
  or;LOK-REQ;U-PLEASE;blk_id                                                    zadost o vydani seznamu hnacich vozidel na danem useku
  or;LOK-REQ;LOK;addr1|addr2|...                                                lokomotivy pro rucni rizeni na zaklde PLEASE regulatoru vybrany
  or;LOK-REQ;DENY;                                                              odmitnuti pozadavku na rucni rizeni

