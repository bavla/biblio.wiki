
# Bibliographic data 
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

#### Partitions

* sort labels of units
* manually/visually identify equivalent units
* create partition

##### Author names

Variations in the first names. Sort (last name, first name).

In the case of multi-alphabet convert names to selected alphabet or use "dictionary".

Converting from Cyrillic to Latin.

##### Journal names

Sort (key, journal name) where key is formed from initials of journal name

#### Dictionaries

[authors](https://github.com/bavla/biblio/raw/master/dat/authors.xlsx)
 
### Problems in producing networks 

Most of the source bibliographic data are semi-structured -- they are available in the form of records from some data base. Selected fields in the record represent different units: names of people, names of journals, keywords, IDs of works, countries, institutions, etc. Unfortunately the names of these units are usually not stored in a standardized way.
* **Synonymy**: Unit names meaning the same. Make a partition. Identify (shrink) equivalent units.
* **Homonymy**: Same unit names having different meanings. Correct the data in your copy of the data base.

When the unit names are extracted from the text the so called  **stopwords** are omitted. The equivalence is automatically determined using stemming or lemmatization.


##### Names  
Many ways to write the name.  Some data bases are trying to standardize the names (DBLP, ZB, ResearcherId). Chinese, 100 names.

##### Keywords
Provided in data or extracted from the text (title, abstract). Key phrases.

There can be also errors (typos) in the data base -- correct them in your copy
of the data base data.

**The best/final solution is to enter data in bibliographic data base in standardized way resolving homonyms.**




 