# Installation

## Textpad

[`text.txt`](https://github.com/bavla/biblio/blob/master/dat/text.txt)
- each word in a separate line
- capitalize
- remove empty lines
- numbering the lines
```
> out <- file("num.txt","w")
> s <- vector('character',6855); for(i in 1:6855) s[i] <- paste(format(i,width=6),"")
> cat(paste("*vertices ",6855),s,sep="\n",file=out)
> close(out)
```

## EmEditor

[[AMiner Citation Networks|acite]]

## Pajek

[`shrink.net`](https://github.com/bavla/biblio/blob/master/dat/shrink.net), [`shrink.clu`](https://github.com/bavla/biblio/blob/master/dat/shrink.clu)
- draw a network, export it in EPS (weights, partition)

## GsView and Ghostscript

- convert *.EPS to *.PDF
- coordinates on the picture
- format / user defined

## Inkscape

- convert *.EPS, *.SVG, ... to *.PDF
- enhance a given picture
- determine borders of the picture
- extract picture from *.PDF

## Excel

- CSV format

## txt2pajek

- convert list of links to Pajek's network

## R

## Python 2 and 3 

- system variables setting for switching between Paython 2 and Python 3

## Zip

## WoS2pajek

## MontyLingua, Pypi - lemmatization

