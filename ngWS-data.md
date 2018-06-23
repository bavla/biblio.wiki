
# Bibliographic data 

> Draga Daša,
>
> click on Edit to edit the text. At the end click to green Save Page at the bottom of the page.
> To comment use this format of quotes.
> About the rules of markdown see 
>
> https://help.github.com/articles/basic-writing-and-formatting-syntax/
>
> lep pozdrav,  Vlado

## Sources of data 
### Typical data 

1. (semi) structured from data bases
1. data from bibliographies

### Networks from bibliographic data 

From special bibliographies ([BibTeX](http://www.math.utah.edu/~beebe/)) and bibliographic services ([Web of Science](http://thomsonreuters.com/products_services/science/science_products/a-z/web_of_science/),[Scopus](http://www.scopus.com/home.url), [SICRIS](http://sicris.izum.si/default.aspx?lang=eng), [CiteSeer](http://citeseer.ist.psu.edu/), [Zentralblatt MATH](http://www.zentralblatt-math.org/zmath/), [Google Scholar](http://scholar.google.com/schhp?hl=en), [DBLP Bibliography](http://www.informatik.uni-trier.de/~ley/db/), [US patent office](http://www.uspto.gov/), [IMDb](http://www.imdb.com/interfaces), and others)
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

#### Creating your own bibliographic data base in Excel

How to describe a network **N** = (**V**,**L**,**P**,**W**)?
In principle the answer is simple - we list its components: nodes **V**, links **L**, node properties **P**, and link weights **W**.


The simplest way is to describe a network **N** by providing (**V**,**P**) and (**L**,**W**) in a form of two tables.

As an example, let us describe a part of network determined by the following works:

[Generalized blockmodeling](http://www.cambridge.org/tw/academic/subjects/sociology/sociology-general-interest/generalized-blockmodeling), [Clustering with relational constraint](http://link.springer.com/article/10.1007%2FBF02293706), [Partitioning signed social networks](http://www.sciencedirect.com/science/article/pii/S0378873308000397), [The Strength of Weak Ties](http://www.journals.uchicago.edu/doi/abs/10.1086/225469).

There are nodes of different types (modes): persons, papers, books, series, journals, publishers; and different relations among them:  author\_of, editor\_of, contained\_in, cites, published\_by.

Both tables are often maintained in Excel. They can be exported as text in [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) (Comma Separated Values) format. 


##### bibNodes.csv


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

##### bibLinks.csv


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



##### Factorization and description of large networks

To save space and improve the computing efficiency we often replace values of categorical variables with integers. In R this encoding is called a **factorization**.

We enumerate all possible values of a given categorical variable (coding table) and afterwards replace each its value by the corresponding index in the coding table.

This approach is used in most programs dealing with large networks. Unfortunately the coding table is often a kind
of meta-data.


##### CSV2Pajek.R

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

##### bib.net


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



% C:\Users\batagelj\work\Python\graph\SVG\EUSN\
##### Bibliographic network -- picture / Pajek
   \centerline{\includegraphics[width=100mm]{bibPic.pdf}}

![Bibliographic network](https://github.com/bavla/biblio/raw/master/pics/bibnet.png)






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
  AU Dipple, H
     Evans, B
  TI The Leicestershire Huntington's disease support group: a social network
     analysis
  SO HEALTH & SOCIAL CARE IN THE COMMUNITY
  LA English
  DT Article
  C1 Rehabil Serv, Troon Way Business Ctr, Leicester LE4 9HA, Leics, England.
  RP Dipple, H, Rehabil Serv, Troon Way Business Ctr, Sandringham
     Suite,Humberstone Lane, Leicester LE4 9HA, Leics, England.
  CR BORGATTI SP, 1992, UCINET 4 VERSION 1 0
     FOLSTEIN S, 1989, HUNTINGTONS DIS DISO
     SCOTT J, 1991, SOCIAL NETWORK ANAL
  NR 3
  TC 3
  PU BLACKWELL SCIENCE LTD
  PI OXFORD
  PA P O BOX 88, OSNEY MEAD, OXFORD OX2 0NE, OXON, ENGLAND
  SN 0966-0410
  J9 HEALTH SOC CARE COMMUNITY
  JI Health Soc. Care Community
  PD JUL
  PY 1998
  VL 6
  IS 4
  BP 286
  EP 289
  PG 4
  SC Public, Environmental & Occupational Health; Social Work
  GA 105UP
  UT ISI:000075092200008
  ER
```

[WoSPajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek)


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

#### Problems in producing networks 

> Dragi Vlado,
>
> I think that the following problems overlaps with the problems stored at [ngWS](https://github.com/bavla/biblio/wiki/ngWS)
> Should I tranfer the text from here to there? 
>
> Problem 1: Quality of descriptions 
> Problem 2: Different cultures 
> Problem 3: Entity identification/resolution 
> Problem 4: Non-Latin alphabets 
> Problem 5: Boundary problem 
>
> lep pozdrav,  Dasa 

Most of the source bibliographic data are semi-structured -- they are available in the form of records from some data base. Selected fields in the record represent different units: names of people, names of journals, keywords, IDs of works, countries, institutions, etc. Unfortunately the names of these units are usually not stored in a standardized way.
* **Synonymy**: Unit names meaning the same. Make a partition. Identify (shrink) equivalent units.
* **Homonymy**: Same unit names having different meanings. Correct the data in your copy of the data base.

When the unit names are extracted from the text the so called  **stopwords** are omitted. The equivalence is automatically determined using stemming or [lemmatization](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:lem).

**Boundary problem**

For small bibliographies where we can inspect, accept and "correct" each entry the "Excel table" approach is sufficient.


#### Partitions

* sort labels of units
* manually/visually identify equivalent units
* create partition


#### Dictionaries

The synonymy and homonymy problems can be solved using dictionaries. See [python template](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:lem#dictionary_lemmatizer) and [dictionaries](http://www.lexiconista.com/datasets/lemmatization/).

[authors](https://github.com/bavla/biblio/raw/master/dat/authors.xlsx)
[Otfried Cheong](https://en.wikipedia.org/wiki/Otfried_Cheong);
[Michael Deza](http://www.mathnet.ru/php/archive.phtml?wshow=paper&jrnid=cheb&paperid=530&option_lang=eng)
 

#### Details

##### Author names
 
Many ways to write the name.  Some data bases are trying to standardize the names (DBLP, ZB, ResearcherId). Chinese, 100 names.

[MathSciNet](https://mathscinet.ams.org/mathscinet/index.html);
[Orcid](https://orcid.org/) enter author name in Search field;
[Scopus](https://www.scopus.com/freelookup/form/author.uri);
[eLibrary](https://elibrary.ru/author_items.asp?authorid=155240) Click on author's name and take the number after `authorid`
```
https://elibrary.ru/author_items.asp?authorid=155240
```



Variations in the first names. Sort (last name, first name).

In the case of multi-alphabet convert names to selected alphabet or use "dictionary".

Converting from Cyrillic to Latin. [Transliteration](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:tralit)


##### Journal names and Books

Sort (key, journal name) where key is formed from initials of journal name

[Books data](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:fmts)

[ISSN]();
[DOI]();
[ISBN]().


##### Keywords
Provided in data or extracted from the text (title, abstract). Key phrases.

There can be also errors (typos) in the data base -- correct them in your copy
of the data base data.

**The best/final solution is to enter data in bibliographic data base in standardized way resolving homonyms.**




 