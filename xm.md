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
Processing Cite.net in Pajek we get the following list of cited only works:
[[Cited only|https://github.com/bavla/biblio/blob/master/dat/Xmetrics/citedOnly.txt]]

## Extra collection for cited only 

We split the collection of the extrs entries in the following way: 1-195 for Vlado and 196-390 for Dasa.    

**Report on Dasa's part:**     
### WoS full descriptions 

I collected 129 articles with full WoS description, 19 articles and 40 books in Bibtex format (from Google scholar).    
I could not / decided not to include 8 following entries: 
```
[ANONYMO(2018):
[ANONYMO(2005):
[ANONYMO(2007):
SCI2_T(2009): some "SCI2 Team" publications 
ZAHEDI_Z(2014): several different works on this year for this author 
CLARIVAT_A(2017): link to Clarivate Analytics
BASTIAN_M(2009)8:361   - Bastian, M., Heymann, S., & Jacomy, M. Gephi: an open source software for exploring and manipulating networks. ICWSM. 2009; 8: 361–2.
BATAGELJ_V(1998)21:47   - Batagelj, V. and Mrvar, A. 1998. Pajek—Program for large network analysis. Connections 21: 47-57.
(for 2 last -- these are the papers for tools)
```

I run 129 works with WoS2Pajek and compared the short names of the articles. In 2 cases we have problems:    
1. 
```
VANDEN_B(2006)68:377 - in CITED ONLY file 
VANDENBE_P(2006)68:377 - in resulting clean.WoS file
```
The work is written by Van Den Besselaar, P - Mapping research topics using word-reference co-occurrences: A method and an exploratory case study     

2. 
```
SEGLEN_P(1997)314:497 - in CITED ONLY file 
SEGLEN_P(1997)314:498 - in resulting clean.WoS file
```
It seems like there is an error in citations -- look at the [article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2126010/).   
Example from `clean.WoS` file:    
```
Seglen P. O., 1997, BRIT MED J, V314, P498
Seglen PO, 1997, BRIT MED J, V314, P497, DOI DOI 10.1136/BMJ.314.7079.497
``` 
I didn't make any changes with these cases.     
Resulting file is `ExtraWoS.txt`.     

### RIS format 
  
I (at first) collected other articles in Bibtex format and thought I will transform them. But the right format is **RIS** (**RefMan** in Google Scholar). Extra 59 descriptions in RIS were collected.     
Then I merged the files and converted to WoS format: 
```
files <- dir()
files
if (is.element(el = "CompleteRIS.txt", set = files) == TRUE) file.remove("CompleteRIS.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "CompleteRIS.txt", sep = "\n", append = TRUE)
}

# RIS to WoS

ris <- readLines("CompleteRIS.txt")
T <- ris[nchar(ris)>0]
writeLines(T,"RIS.txt")

T <- gsub("^JO","SO",
          gsub("^AD","PI",
               gsub("^SP","BP",
                    gsub("^A1","AU",
                         gsub("^T1","TI",
                              gsub("^Y1","PY",
                                   gsub("^PB","PU",
                                        gsub("^KW","DE",
                                             gsub("^TY (\\S)(\\S*)","PT \\1",
                                                  gsub("  -","",ris[nchar(ris)>0]))))))))))

Encoding(T) <- "UTF-8"
writeLines(T,"RIS.WoS")
```

I run WoS2Pajek to check whether all short names are the same.    
There were some inconsistencies (first name - how it is written in Cited Only, second - in produced file, after # - what transformation was done): 
```
MANDELBR_B(1953):486  --> MANDELBR_B(1953)84:486 # deleted vol.
ROUSSEAU_R(1997)1: ---> ROUSSEAU_R(1997) # added vol.
SCHUMPET_J(1934): ---> SCHUMPET_J(1934)46: #deleted vol.
WHITE_H(1990):84 ---> WHITE_H(1990)84:106 #deleted BP
ROGERS_E(2003): ---> ROGERS_E(2003)551:  # deleted vol. 
ROUSSEAU_R(2006)1:23 ---> ROUSSEAU_R(2006): # added SO, BP, EP 
IJIRI_Y(1977): ---> IJIRI_Y(1977)24: # deleted vol. 
MANDELBR_B(1977): ---> MANDELBR_B(1977)706: # deled vol. 
MARSHAKO_I(1973):3 ---> MARSHAKO_I(1973): #added pages and SO 
```
```
DENOOY_W(2005): ---> ??? MRVAR_A(2005): # added AU - De Nooy, Wouter
CHADEGAN_A(2013)9:18 ---> ??? AGHAEICH_A(2013)9:18 # Aghaei Chadegani --> Chadegani Aghaei
BORNER_K(2010): ---> BRNER_K(2010): # changed AU --> Borner
```
Then I had 
```
WHITE_H(1990):84 ---> WHITE_H(1990):84
```
Saved as
```
PT B
TI Author co-citation analysis: Overview and defense
AU White, Howard D
SO Scholarly communication and bibliometrics
BP 84
EP 106
PY 1990
PU Newbury Park, CA: Sage Publications
ER 
```
Checked again, everything is fine. Resulting file is `RIS_final.WoS`. 