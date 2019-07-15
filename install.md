# Installation

## Textpad

[[`text.txt`|https://github.com/bavla/biblio/blob/master/dat/text.txt]]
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