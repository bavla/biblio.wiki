# Problem 3: Entity identification/resolution

#### Author names

Lorenzo Bartolini from [Letters to Juliet](https://en.wikipedia.org/wiki/Letters_to_Juliet)
 
- Many ways to write the name. Some data bases are trying to standardize the names (DBLP, ZB, ResearcherId). Chinese, 100 names.

  [MathSciNet](https://mathscinet.ams.org/mathscinet/index.html);
  [Orcid](https://orcid.org/) - Enter author name in Search field   
  [Scopus](https://www.scopus.com/freelookup/form/author.uri);
  [eLibrary](https://elibrary.ru/author_items.asp?authorid=155240) - Click on author's name   
and take the number after `authorid`
```
https://orcid.org/0000-0002-0240-9446
https://elibrary.ru/author_items.asp?authorid=155240
```

- Variations in the first names: Sort (last name, first name).

- Multi-alphabet (names written in different languages) - convert names to selected alphabet or use "dictionary".
  - Converting from Cyrillic to Latin. [Transliteration](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:tralit)


#### Journal names and Books

- Form a key from initials of journal nameke and sort (key, journal name)

- [Books data](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:fmts)
[ISSN]();
[DOI]();
[ISBN]().


#### Keywords
Provided in data or extracted from the text (title, abstract). Key phrases.
- Errors (typos) in the data base -- correct them in your copy of the data base data.

#### Synonyms, homonyms

- Synonymy: Unit names meaning the same.   
  Diferent names for the same person: [Otfried Cheong](https://en.wikipedia.org/wiki/Otfried_Cheong); [Michael Deza](http://www.mathnet.ru/php/archive.phtml?wshow=paper&jrnid=cheb&paperid=530&option_lang=eng)   

- Homonymy: Same unit names having different meanings.    
  Same names for different people: [authors](https://github.com/bavla/biblio/raw/master/dat/authors.xlsx)   

*How to deal with*:
  - normalization - at data entry   

  - standardization - use standards whenever possible   
    - [ORCID](https://orcid.org/)
    - [DOI](https://www.doi.org/)
    - [ISBN](https://isbnsearch.org/)
    - [ISSN](http://www.issn.org/) standard abreviations: [JAS](https://www.abbreviations.com/jas.php), [LTWA](http://www.issn.org/services/online-services/access-to-the-ltwa/), [WoS](https://images.webofknowledge.com/images/help/WOS/A_abrvjt.html),[Caltech](https://www.library.caltech.edu/journal-title-abbreviations)   

  - "dictionaries"   
    When the unit names are extracted from the text the so called  **stopwords** are omitted. The equivalence is     automatically determined using stemming or [lemmatization](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:lem).   
    [lemmatization lists](https://github.com/michmech/lemmatization-lists) / [dictionaries](http://www.lexiconista.com/datasets/lemmatization/)      
    [python template](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:lem#dictionary_lemmatizer)   
    [keywords](https://www.wordstream.com/keywords) -  keyword recommendations

 - for synonymy: sort labels of units, manually/visually identify equivalent units, create partition, (shrink) equivalent units.
 
 - for homonymy: correct the data in your copy of the data base.

 - ISI names: The usual ISI name of a work (field CR in WoS)   
```
LEFKOVITCH LP, 1985, THEOR APPL GENET, V70, P585   
```   
   has the following structure
```   
AU + ’, ’ + PY + ’, ’ + SO[:20] + ’, V’ + VL + ’, P’ + BP
```   
   In WoS the same work can have different ISI names. To improve the precission the program WoS2Pajek supports also short names. They have the format:   
```
LastNm[:8] + ’ ’ + FirstNm[0] + ’(’ + PY + ’)’ + VL + ’:’ + BP   
```
   For example: `LEFKOVIT L(1985)70:585`   
   From the last names with prefixes `VAN`, `DE`, . . . the space is deleted.   

**The best/final solution is to enter data in bibliographic data base in standardized way resolving homonyms.**

## From ESNAM 2

Another problem that often occurs when defining
the set of nodes is the identification (entity
resolution, disambiguation) of nodes. The unit
corresponding to a node can have different
names (synonymy), or the same name can denote
different units (homonymy or ambiguity). For
example, in a bibliography on mathematics from
Zentralblatt MATH, the names Borštnik, N. S.
Mankoč; Mankoč Borštnik, N.;
Mankoč-Borštnik, Norma; Mankoč Borštnik,
Norma Susana; Mankoc-Borstnik, N.S.; and
Mankoč Borštnik, N.S. belong to the same author.
On the other hand, in Zentralblatt MATH at least
two different Smith, John W. are recorded,
because publications of the author(s) with this
name spanned from 1868 to 2007. There are at
least 623 different mathematicians with the name
Zhang, Li in the MathSciNet Database. Its editors
are trying hard, from the year 1985, to resolve the
author’s identification problem (Martin et al.
2013) during the data entry phase. 

## From ZB

appeared twice or even more times under different names in the network WA because of
only the partial unification of their names. We made a partition of the set of authors by
collecting different appearances of the same author. For example O’Regan, Donal is once
written as oregan.donal and another time as o’regan.d. This author has a ZBunified
name oregan.donal, but sometimes his unified name is not written and in such cases
our program for the data conversion creates it from the full author’s name O’Regan, Donal
and gets unified-like name o’regan.d. Another author with similar problem is Pecˇaric´,
Josip E. His unified ZB-name is pecaric.josip-e, sometimes unified name is not
written and we get pecaric.j and pecaric.j-e because of two different writings of
his full name: Pecˇaric´, J. and Pecˇaric´, J. E. Yet another source of problems is the writing of
Eastern European surnames: Krachkovskij, A. P., and Krachkovskii, A. P. are probably
representing the same author.
The partition of author’s names solved the unification problem only partially. We also
used the AMS identification of authors (TePaske-King and Richert 2014) for help with the
unification problem. All the following analyses were made after the additional unification
of different appearances of the same author names.
We also solved the problem with journals. Different names of the same journal were
replaced by a single name—from 3158 journal names we obtained 2665 unique journal
names.