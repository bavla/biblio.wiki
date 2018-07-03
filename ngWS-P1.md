# Problem 1: Descriptions

Most of the source bibliographic data are semi-structured -- they are available in the form of records from some data base. Selected fields in the record represent different units: names of people, names of journals, keywords, IDs of works, countries, institutions, etc. Unfortunately the names of these units are usually not stored in a standardized way.

- detail of description (list of attributes)
- completness of description (all authors?)

- [Citation formats](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:citef): 
Different academic styles, guided by different associations: [MLA](https://en.wikipedia.org/wiki/MLA_Style_Manual)  (Modern Language Association of America ), [APA](https://en.wikipedia.org/wiki/APA_style) (American Psychological Association), [Chicago](https://en.wikipedia.org/wiki/The_Chicago_Manual_of_Style) (University of Chicago Press), [AMA](https://en.wikipedia.org/wiki/AMA_Manual_of_Style) (American Medical Association),  [SCE](https://en.wikipedia.org/wiki/Council_of_Science_Editors) (Council of Science Editors), [GOST](https://ru.wikisource.org/wiki/%D0%93%D0%9E%D0%A1%D0%A2_%D0%A0_7.0.5%E2%80%942008) (Russian state standard). 

[source](https://www.jstor.org/stable/j.ctt1r2fg1)   
APA:
```
White, H. (2008). Identity and Control: How Social Formations Emerge (Second Edition). 
PRINCETON; OXFORD: Princeton University Press.
```
MLA:
```
White, Harrison C. Identity and Control: How Social Formations Emerge (Second Edition). 
Princeton University Press, 2008. 
```
Chicago:
```
White, Harrison C. Identity and Control: How Social Formations Emerge (Second Edition). 
PRINCETON; OXFORD: Princeton University Press, 2008. 
```
GOST:
```
White H. C. Identity and control. – Princeton University Press, 2008.
```

- [Bibliographic formats](http://vladowiki.fmf.uni-lj.si/doku.php?id=pro:bib:fmts):

[BibTex](https://en.wikipedia.org/wiki/BibTeX) (LaTeX style):
```
@book{white2012identity,
  title={Identity and control},
  author={White, Harrison C},
  year={2012},
  publisher={Princeton University Press}
}
```
[EndNote](https://en.wikipedia.org/wiki/EndNote) (Clarivate Analytics):
```
%0 Book
%T Identity and control
%A White, Harrison C
%D 2012
%I Princeton University Press
```
[RIS](https://en.wikipedia.org/wiki/RIS_(file_format)) (Research Information Systems style):
```
TY  - BOOK
TI  - Identity and Control
AU  - White, Harrison C.
AB  - <p>In this completely revised edition ...</p>
PB  - Princeton University Press
PY  - 2008
SN  - 9780691137155
T1  - How Social Formations Emerge (Second Edition)
UR  - http://www.jstor.org/stable/j.ctt1r2fg1
ER  - 
```

[Graph products](https://github.com/bavla/biblio/tree/master/dat/sandi)

A typical description in bibliographies from books and (survey) papers contains the following elements:

- Names of authors; some times not complete (et al.)
```
WASSERMAN S, 1994, SOCILA NETWORK ANAL
```
for 
```
Wasserman, S., & Faust, K. (1994). Social network analysis: 
Methods and applications (Vol. 8). Cambridge university press.
```
- Title
- Publication year (date)

for papers:

- Journal
- Volume
- Issue
- Pages

for books:

- Publisher (Company, Place)

> examples