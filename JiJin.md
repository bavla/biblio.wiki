# Ji and Jin data set

Pengsheng Ji, Jiashun Jin: [[https://arxiv.org/abs/1410.2840|Coauthorship and Citation Networks for Statisticians]]. [[http://www.stat.uga.edu/directory/people/pengsheng-ji|Pengsheng Ji page]], [[http://www.stat.uga.edu/sites/default/files/psji/SCC2016-with-abs.zip|data/ZIP]]

To transform this data set to Pajek format we first extract (using R) from the file `paperList.txt` the files `DOI.nam` (DOI IDs of papers), `year.clu` (publication year), and `title.txt` (paper title):
```
> wdir <- "C:/Users/batagelj/Documents/papers/2019/Moskva/summer/data/JiJin"
> setwd(wdir)
> P <- read.csv("./paperList.txt",header=TRUE)
> dim(P)
[1] 3248    5
> colnames(P)
[1] "DOI"       "year"      "title"     "citCounts" "abstract" 
> nw <- nrow(P)
> out <- file("year.clu","w")
> cat(paste("*vertices ",nw),P$year,sep="\n",file=out)
> close(out)
> out <- file("DOI.nam","w")
> cat(paste("*vertices ",nw),as.character(P$DOI),sep="\n",file=out)
> close(out) 
> out <- file("title.txt","w")
> cat(paste("*vertices ",nw),as.character(P$title),sep="\n",file=out)
> close(out)

> out <- file("num.txt","w")
> s <- vector('character',6855); for(i in 1:6855) s[i] <- paste(format(i,width=6),"")
> cat(paste("*vertices ",6855),s,sep="\n",file=out)
> close(out)
```
