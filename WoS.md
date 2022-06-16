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

### Omrežje cite

* Preberemo cite
```
==============================================================================
1. C:\Users\markb\OneDrive\Vlado\WoS novo\Cite.net (56408)
==============================================================================
Number of vertices (n): 56408
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                104188              0
----------------------------------------------------------
Number of loops                           3              0
Number of multiple lines                148              0
----------------------------------------------------------

Density [loops allowed] = 0.00003274
Average Degree = 3.69408595
```

