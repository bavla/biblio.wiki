# Ji and Jin data set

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
```
