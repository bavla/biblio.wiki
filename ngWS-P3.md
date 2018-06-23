# Problem 3: Entity identification/resolution
- synonyms, homonyms
  - normalization - at data entry
  - standardization - use standards whenever possible
    - [ORCID](https://orcid.org/)
    - [DOI](https://www.doi.org/)
    - [ISBN](https://isbnsearch.org/)
    - [ISSN](http://www.issn.org/) standard abreviations: [JAS](https://www.abbreviations.com/jas.php), [LTWA](http://www.issn.org/services/online-services/access-to-the-ltwa/), [WoS](https://images.webofknowledge.com/images/help/WOS/A_abrvjt.html),[Caltech](https://www.library.caltech.edu/journal-title-abbreviations),
  - syninimity: Unit names meaning the same. Make a partition. Identify (shrink) equivalent units.
  - homonymy: Same unit names having different meanings. Correct the data in your copy of the data base.
  - "dictionaries": 
    The synonymy and homonymy problems can be solved using dictionaries. See [python template](http://vladowiki.fmf.uni-    lj.si/doku.php?id=pro:bib:lem#dictionary_lemmatizer) and [dictionaries]    (http://www.lexiconista.com/datasets/lemmatization/).

    [authors](https://github.com/bavla/biblio/raw/master/dat/authors.xlsx)
    [Otfried Cheong](https://en.wikipedia.org/wiki/Otfried_Cheong);
    [Michael Deza](http://www.mathnet.ru/php/archive.phtml?wshow=paper&jrnid=cheb&paperid=530&option_lang=eng)

    When the unit names are extracted from the text the so called  **stopwords** are omitted. The equivalence is     automatically determined using stemming or [lemmatization](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:lem).

    [keywords](https://www.wordstream.com/keywords) [lemmatization lists](https://github.com/michmech/lemmatization-lists)