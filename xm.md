# X-metrics data set

  1. [[Bibliometrics|http://vlado.fmf.uni-lj.si/Pub/networks/Data/WoS/bibliometrics.zip]]
  1. [[Scientometrics|http://vlado.fmf.uni-lj.si/Pub/networks/Data/WoS/scientometrics.zip]]
  1. [[Altmetrics|http://vlado.fmf.uni-lj.si/Pub/networks/Data/WoS/altmetrics.zip]]

We added to altmetrics also other Xmetrics:

altmetric* OR cybermetric* OR webometric* OR librametric* OR informetric*  

We tried also the query from the paper Bar-Ilan:_Informetrics at the beginning of the 21st century; A review:

citation analys* OR co$citation analys* OR patent analys* OR self?citation* OR science policy OR research policy OR impact factor* OR h?index OR Hirsch index OR Zipf OR Bradford OR Lotka OR collaboration network* OR co$authorship network*

It gives a very large number of hits: 1,329,204 in all WoS bases and  693,385 in the core base.

We also tried some single keyword queries:
patent analys* 24,234;   
h?index OR Hirsch index 796;    
Zipf OR Bradford OR Lotka 12,711;     
collaboration network* OR co$authorship network* 63,615;    
collaboration network* 63,450;    
co$authorship network* 524;    
co$citation analys* 997;    
bibliographic coupling 558.    

We decided to consider only the specialized additional queries 

For `Zipf OR Bradford OR Lotka` Daria got: 
```
Результаты: 10 527
(из Web of Science Core Collection)
Вы искали: ТЕМА: (Zipf) OR ТЕМА: (Bradford) OR ТЕМА: (Lotka)
Период: Все годы. Указатели: SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, BKCI-S, BKCI-SSH, ESCI.
```
According to the titles and abstracts of the first works, they are not in the topic. 

Lotka has a lot of hits for Lotka-Volterra. If we exclude it

 (Zipf OR Bradford OR (Lotka NOT Lotka-Volterra))

we get 5,787 hits. Also the keyword Bradford has non X-metrics links - we consider them as a noise.

We joined all files into Xmetrics.WoS and processed it with WoS2Pajek. We got the following Pajek files:

```
number of works      =  481521
number of authors    =  211929
number of journals   =  41511
number of keywords   =  23165
number of records    =  26038
number of duplicates =  3114
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt

*** FILES:
year of publication partition: C:\...\Xmetrics\Year.clu
described / cited only partition: C:\...\Xmetrics\DC.clu
number of pages vector: C:\...\Xmetrics\NP.vec
citation network: C:\...\Xmetrics\Cite.net
works X journals network: C:\...\Xmetrics\WJ.net
works X keywords network: C:\...\Xmetrics\WK.net
works X authors  network: C:\...\Xmetrics\WA.net
finished: Wed Jul 24 11:39:53 2019
time used:  0:09:35.233000

```