# Analiza WoS

### Uvod
* po WoSu iskali keywords "handball"
* s programom WoS2Pajek predelali v omrežje

### Inormacije o ustvarjenih datotekah
```
number of works      =  56408
number of authors    =  33779
number of journals   =  6798
number of keywords   =  14952
number of records    =  2886 -> št. zadetkov
number of duplicates =  0
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt

*** FILES:
year of publication partition: C:/Users/vlado/work2/mark/WoS\Year.clu
described / cited only partition: C:/Users/vlado/work2/mark/WoS\DC.clu
number of pages vector: C:/Users/vlado/work2/mark/WoS\NP.vec
citation network: C:/Users/vlado/work2/mark/WoS\Cite.net
works X journals network: C:/Users/vlado/work2/mark/WoS\WJ.net
works X keywords network: C:/Users/vlado/work2/mark/WoS\WK.net
works X authors  network: C:/Users/vlado/work2/mark/WoS\WA.net
finished: Sat Jun 11 04:30:01 2022
```

## Dopolnjevanje omrežja

Omrežje dopolnimo tako, da podatkom iz WoS dodamo opise končnih (cited-only) del, na katerih se druga dela zelo pogosto sklicujejo.
Podatke o posameznem končnem delu poiščemo na Googlu in dodamo naslednje podatke
```
PT J
AU Priimek1, Z
   Priimek2, Z
   Priimek3, Z
   Priimek4, Z
TI Naslov
SO Revija
LA English
DT Article
DE geslo1; geslo2; geslo3; geslo4
PY leto
VL knjiga
IS zvezek
BP prvastran
EP zadnjastran
ER
```
Na primer za delo <t>HEWETT_T(2005)33:492</t>
```
```

```
```

```
```
