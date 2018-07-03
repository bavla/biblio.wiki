
# Bibliographic data 

## Structure of bibliographic data

### Examples from bibliographies

#### Survey paper
```
Granovetter, M. (1983). The strength of weak ties: A network theory revisited. 
Sociological theory, 201-233.

Albert, R., & Barabási, A. L. (2002). Statistical mechanics of complex networks. 
Reviews of modern physics, 74(1), 47.

Batagelj V., Ferligoj A., Squazzoni F. The emergence of a field: a network analysis 
of research on peer review //Scientometrics. – 2017. – Т. 113. – №. 1. – С. 503-532.
```

#### Book
```
White, Harrison C. Identity and Control: How Social Formations Emerge (Second Edition). 
PRINCETON; OXFORD: Princeton University Press, 2008.

Burt R. S. Structural holes: The social structure of competition. – Harvard university press, 2009.

Batagelj, Vladimir, Andrej Mrvar, and Wouter de Nooy. "Exploratory social network analysis with Pajek." (2008).
```

#### Bibliography of scientific community 

### Collecting data from bibliographic databases

#### Records from BiBTeX 


```
  @Article{int:Mizuno1,
    author =       "S. Mizuno",
    title =        "An ${O(n^{3}L)}$ algorithm using a sequence for
                   linear complementarity problems",
    journal =      "Journal of the Operations Research Society of Japan",
    volume =       "33",
    year =         "1990",
    pages =        "66--75",
  }
  
  @InCollection{int:Vorst1,
    author =       "{J. G. G. van de} Vorst",
    title =        "An attempt to use parallel computing in large scale
                   optimisation",
    booktitle =    "Logistics, Where Ends Have to Meet~: Proceedings of
                   the Shell Conference on Logistics in Apeldoorn, The
                   Netherlands, November 1988",
    editor =       "{C. F. H. van} Rijn",
    year =         "1989",
    pages =        "112--119",
    publisher =    "Pergamon Press",
    address =      "Oxford, United Kingdom",
  }
```

[Bib2Pajek.py](http://vlado.fmf.uni-lj.si/seminar/05apr06/bib2pajek.py)



#### Records from DBLP 

```xml
  <article mdate="2004-01-15" key="journals/arscom/BeinekeGL97">
  <author>Lowell W. Beineke</author>
  <author>Wayne Goddard</author>
  <author>Marc J. Lipman</author>
  <title>Graphs with Maximum Edge-Integrity.</title>
  <year>1997</year>
  <volume>46</volume>
  <journal>Ars Comb.</journal>
  <url>db/journals/arscom/arscom46.html#BeinekeGL97</url>
  </article>
  
  <inproceedings mdate="2004-12-09" key="conf/sigcse/BermanD96">
  <author>A. Michael Berman</author>
  <author>Robert C. Duvall</author>
  <title>Thinking about binary trees in an object-oriented world.</title>
  <pages>185-189</pages>
  <year>1996</year>
  <crossref>conf/sigcse/1996</crossref>
  <booktitle>SIGCSE</booktitle>
  <ee>http://doi.acm.org/10.1145/236536</ee>
  <url>db/conf/sigcse/sigcse1996.html#BermanD96</url>
  </inproceedings>
```

[DBLP2Pajek.py](http://vlado.fmf.uni-lj.si/seminar/05apr06/dblp2pajek.py)



#### Records from Zentralblatt Math 

```
  an  00549739
  ai  gross.mark-d
  is  ISSN 0025-5874; ISSN 1432-1823
  au  Gross, Mark
  py  1993
  cc  *14M15 14J15
  ti  Surfaces of bidegree $(3,n)$ in $\text{Gr}(1,\bbfP\sp 3)$.
  ut  congruence; family of lines
  so  Math. Z. 212, No.1, 73-106 (1993).
  an  01488230
  ai  tiras.yuecel; harmanci.abdullah; -
  is  ISSN 0092-7872; ISSN 1532-4125
  au  T{\i}ra\D{s}, Y\"ucel; Harmanc{\i}, Abdullah; Smith, P.F.
  py  2000
  cc  *13A15 13C05
  ti  Some remarks on dense submodules of multiplication modules.
  ut  multiplication module; dense submodule
  so  Commun. Algebra 28, No.5, 2291-2296 (2000).
  se  00000057  Communications in Algebra  Commun. Algebra 0092-7872; 1532-4125
```

[ZBml.py](http://vlado.fmf.uni-lj.si/pub/progs/ZBml.py)


#### Record from Web of Science 

```
PT J
AU Elmer, T
   Boda, Z
   Stadtfeld, C
TI The co-evolution of emotional well-being with weak and strong friendship
   ties
SO NETWORK SCIENCE
LA English
DT Article
DE social networks; ordered stochastic actor-oriented models [...]
ID ADOLESCENT DEPRESSIVE SYMPTOMS;[...]
AB Social ties are strongly related to well-being. But what characterizes this relationship? [...]
C1 [Elmer, Timon; Boda, Zsofia; Stadtfeld, Christoph] Swiss Fed Inst Technol, 
Chair Social Networks, Dept Humanities Social & Polit Sci, Zurich, Switzerland.
RP Elmer, T (reprint author), Swiss Fed Inst Technol, Chair Social Networks, 
Dept Humanities Social & Polit Sci, Zurich, Switzerland.
EM timon.elmer@gess.ethz.ch; [...]
CR Aharony N, 2011, PERVASIVE MOB COMPUT, V7, P643, DOI 10.1016/j.pmcj.2011.09.004
   Baerveldt C., 2004, CONNECTIONS, V26, P11
   Reis H. T., 2000, HDB RES METHODS SOCI
   Ripley Ruth M., 2015, MANUAL RSIENA
   ...
NR 83
TC 1
PU CAMBRIDGE UNIV PRESS
PI NEW YORK
PA 32 AVENUE OF THE AMERICAS, NEW YORK, NY 10013-2473 USA
SN 2050-1242
J9 NETW SCI
JI Netw. Sci.
PD SEP
PY 2017
VL 5
IS 3
BP 278
EP 307
DI 10.1017/nws.2017.20
PG 30
SC Social Sciences - Other Topics
GA FF0AM
UT WOS:000408564600003
ER
```

[WoSPajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek)

### Structure of bibliographic data

prepare the scheme

--> works authors keywords journals issue editor publisher ... 

## Networks from bibliographic data 

From bibliographies from books and survey papers, special bibliographies ([BibTeX](http://www.math.utah.edu/~beebe/)) and bibliographic services ([Web of Science](http://thomsonreuters.com/products_services/science/science_products/a-z/web_of_science/),[Scopus](http://www.scopus.com/home.url), [SICRIS](http://sicris.izum.si/default.aspx?lang=eng), [CiteSeer](http://citeseer.ist.psu.edu/), [Zentralblatt MATH](http://www.zentralblatt-math.org/zmath/), [Google Scholar](http://scholar.google.com/schhp?hl=en), [DBLP Bibliography](http://www.informatik.uni-trier.de/~ley/db/), [US patent office](http://www.uspto.gov/), [IMDb](http://www.imdb.com/interfaces), and others)
we can derive some two-mode networks on selected topics:
* works ✕ authors (**WA**),
* works ✕ keywords (**WK**);
and from some data also the network
* works ✕ classification (**WC**), 
and the one-mode citation network
* works ✕ works (**Ci**);
where works include papers, reports, books, patents etc.

Besides this we get also at least the partition of works by the journal or publisher, the partition
of works by the publication year, and the vector of number of pages.

### Creating your own bibliographic data base in Excel

How to describe a network **N** = (**V**,**L**,**P**,**W**)?
In principle the answer is simple - we list its components: nodes **V**, links **L**, node properties **P**, and link weights **W**.


The simplest way is to describe a network **N** by providing (**V**,**P**) and (**L**,**W**) in a form of two tables.

As an example, let us describe a part of network determined by the following works:

[Generalized blockmodeling](http://www.cambridge.org/tw/academic/subjects/sociology/sociology-general-interest/generalized-blockmodeling), [Clustering with relational constraint](http://link.springer.com/article/10.1007%2FBF02293706), [Partitioning signed social networks](http://www.sciencedirect.com/science/article/pii/S0378873308000397), [The Strength of Weak Ties](http://www.journals.uchicago.edu/doi/abs/10.1086/225469).

There are nodes of different types (modes): persons, papers, books, series, journals, publishers; and different relations among them:  author\_of, editor\_of, contained\_in, cites, published\_by.

Both tables are often maintained in Excel. They can be exported as text in [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) (Comma Separated Values) format. 


#### bibNodes.csv


```
name;mode;country;sex;year;vol;num;fPage;lPage;x;y
"Batagelj, Vladimir";person;SI;m;;;;;;809.1;653.7
"Doreian, Patrick";person;US;m;;;;;;358.5;679.1
"Ferligoj, Anuška";person;SI;f;;;;;;619.5;680.7
"Granovetter, Mark";person;US;m;;;;;;145.6;660.5
"Moustaki, Irini";person;UK;f;;;;;;783.0;228.0
"Mrvar, Andrej";person;SI;m;;;;;;478.0;630.1
"Clustering with relational constraint";paper;;;1982;47;;413;426;684.1;380.1
"The Strength of Weak Ties";paper;;;1973;78;6;1360;1380;111.3;329.4
"Partitioning signed social networks";paper;;;2009;31;1;1;11;408.0;337.8
"Generalized Blockmodeling";book;;;2005;24;;1;385;533.0;445.9
"Psychometrika";journal;;;;;;;;741.8;086.1
"Social Networks";journal;;;;;;;;321.4;236.5
"The American Journal of Sociology";journal;;;;;;;;111.3;168.9
"Structural Analysis in the Social Sciences";series;;;;;;;;310.4;082.8
"Cambridge University Press";publisher;UK;;;;;;;534.3;238.2
"Springer";publisher;US;;;;;;;884.6;174.0
```

[bibNodes.csv](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bibNodes.csv)

In large networks, to avoid the empty cells, we split a network to some subnetworks - a collection.

#### bibLinks.csv


```
from;relation;to
"Batagelj, Vladimir";authorOf;"Generalized Blockmodeling"
"Doreian, Patrick";authorOf;"Generalized Blockmodeling"
"Ferligoj, Anuška";authorOf;"Generalized Blockmodeling"
"Batagelj, Vladimir";authorOf;"Clustering with relational constraint"
"Ferligoj, Anuška";authorOf;"Clustering with relational constraint"
"Granovetter, Mark";authorOf;"The Strength of Weak Ties"
"Granovetter, Mark";editorOf;"Structural Analysis in the Social Sciences"
"Doreian, Patrick";authorOf;"Partitioning signed social networks"
"Mrvar, Andrej";authorOf;"Partitioning signed social networks"
"Moustaki, Irini";editorOf;"Psychometrika"
"Doreian, Patrick";editorOf;"Social Networks"
"Generalized Blockmodeling";containedIn;"Structural Analysis in the Social Sciences"
"Clustering with relational constraint";containedIn;"Psychometrika"
"The Strength of Weak Ties";containedIn;"The American Journal of Sociology"
"Partitioning signed social networks";containedIn;"Social Networks"
"Partitioning signed social networks";cites;"Generalized Blockmodeling"
"Generalized Blockmodeling";cites;"Clustering with relational constraint"
"Structural Analysis in the Social Sciences";publishedBy;"Cambridge University Press"
"Psychometrika";publishedBy;"Springer"
```

[bibLinks.csv](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bibLinks.csv)



#### Factorization and description of large networks

To save space and improve the computing efficiency we often replace values of categorical variables with integers. In R this encoding is called a **factorization**.

We enumerate all possible values of a given categorical variable (coding table) and afterwards replace each its value by the corresponding index in the coding table.

This approach is used in most programs dealing with large networks. Unfortunately the coding table is often a kind
of meta-data.
> I dont quite understand the last phrase about meta-data, we shoud discuss it. Dasa.


#### CSV2Pajek.R

```
# transforming CSV file to Pajek files
# by Vladimir Batagelj, June 2016
setwd("C:/Users/batagelj/work/Python/graph/SVG/EUSN")
colC <- c(rep("character",4),rep("integer",7)); nas <- c("","NA","NaN")
nodes <- read.csv2("bibNodes.csv",encoding='UTF-8',colClasses=colC,na.strings=nas)
n <- nrow(nodes); M <- factor(nodes$mode); S <- factor(nodes$sex)
mod <- levels(M); sx <- levels(S); S <- as.numeric(S); S[is.na(S)] <- 0
links <- read.csv2("bibLinks.csv",encoding='UTF-8',colClasses="character")
F <- factor(links$from,levels=nodes$name,ordered=TRUE)
T <- factor(links$to,levels=nodes$name,ordered=TRUE)
R <- factor(links$relation); rel <- levels(R)
net <- file("bib.net","w"); cat('*vertices ',n,'\n',file=net)
clu <- file("bibMode.clu","w"); sex <- file("bibSex.clu","w")
cat('%',file=clu); cat('%',file=sex)
for(i in 1:length(mod)) cat(' ',i,mod[i],file=clu)
cat('\n*vertices ',n,'\n',file=clu)
for(i in 1:length(sx)) cat(' ',i,sx[i],file=sex)
cat('\n*vertices ',n,'\n',file=sex)
for(v in 1:n) {
  cat(v,' "',nodes$name[v],'"\n',sep='',file=net);
  cat(M[v],'\n',file=clu); cat(S[v],'\n',file=sex)
}
for(r in 1:length(rel)) cat('*arcs :',r,' "',rel[r],'"\n',sep='',file=net)
cat('*arcs\n',file=net)
for(a in 1:nrow(links))
  cat(R[a],': ',F[a],' ',T[a],' 1 l "',rel[R[a]],'"\n',sep='',file=net)
close(net); close(clu); close(sex)
```

[CSV2Pajek.R](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/CSV2Pajek.R)

#### bib.net


```
 *vertices  16                                           *arcs
 1 "Batagelj, Vladimir"                                  1: 1 10 1 l "authorOf"
 2 "Doreian, Patrick"                                    1: 2 10 1 l "authorOf"
 3 "Ferligoj, Anuška"                                    1: 3 10 1 l "authorOf"
 4 "Granovetter, Mark"                                   1: 1 7 1 l "authorOf"
 5 "Moustaki, Irini"                                     1: 3 7 1 l "authorOf"
 6 "Mrvar, Andrej"                                       1: 4 8 1 l "authorOf"
 7 "Clustering with relational constraint"               4: 4 14 1 l "editorOf"
 8 "The Strength of Weak Ties"                           1: 2 9 1 l "authorOf"
 9 "Partitioning signed social networks"                 1: 6 9 1 l "authorOf"
 10 "Generalized Blockmodeling"                          4: 5 11 1 l "editorOf"
 11 "Psychometrika"                                      4: 2 12 1 l "editorOf"
 12 "Social Networks"                                    3: 10 14 1 l "containedIn"
 13 "The American Journal of Sociology"                  3: 7 11 1 l "containedIn"
 14 "Structural Analysis in the Social Sciences"         3: 8 13 1 l "containedIn"
 15 "Cambridge University Press"                         3: 9 12 1 l "containedIn"
 16 "Springer"                                           2: 9 10 1 l "cites"
 *arcs :1 "authorOf"                                     2: 10 7 1 l "cites"
 *arcs :2 "cites"                                        5: 14 15 1 l "publishedBy"
 *arcs :3 "containedIn"                                  5: 11 16 1 l "publishedBy"
 *arcs :4 "editorOf"
 *arcs :5 "publishedBy"
```

[bib.net](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.net), [bibMode.clu](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bibMode.clu), [bibSex.clu](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bibSex.clu);  [bib.paj](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj),  [bib.ini](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.ini).


#### Bibliographic network -- picture / Pajek

![Bibliographic network](https://github.com/bavla/biblio/raw/master/pics/bibnet.png)





### Transforming bibliographic data into networks

```
              Data Base
                  │
               Queries
                  ↓              
          Local copy of hits   ←─────────────────┐
                  │                              │
          Conversion program                Adding and
                  ↓                       correcting data      
               Networks                          │
                  ├←───────────────────┐         ├←──────┐
                  ↓               Partitions     │   Additional        
              Cleaning            extracting     │    sources
             Completing           shrinking      │
                  ├────────────────────┘         │
                  ├──────────────────────────────┘
                  ↓              
            Networks for
              analysis
```

> make comments about the above scheme 

Complementing:
- missing
- Missing



 