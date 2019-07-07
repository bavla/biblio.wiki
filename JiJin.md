# Ji and Jin data set

Pengsheng Ji, Jiashun Jin: [Coauthorship and Citation Networks for Statisticians](https://arxiv.org/abs/1410.2840). Annals of Applied Statistics with discussion,  Vol. 10, No. 4, 1779-1812.

[Pengsheng Ji page](http://www.stat.uga.edu/directory/people/pengsheng-ji), [data/ZIP](http://www.stat.uga.edu/sites/default/files/psji/SCC2016-with-abs.zip).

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
Using the created files we transform manually (using TextPad) the files `paperCitAdj.txt` and `authorPaperBiadj.txt` into corresponding Pajek matrix files `paperCite.mat` and `authorPaper.mat`. The file `num.txt` is used for numbering of nodes. We read matrix files into Pajek and save them as Pajek network files `paperCite.net` and `authorPaper.net`.   
```
==============================================================================
Info on 2-Mode Network 3. \2019\Moskva\summer\data\JiJin\authorPaper.mat [2-Mode] (6855)
==============================================================================
Number of vertices (n): 6855
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           7655
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3607, Cols=3248
Average Degree = 2.23340627

==============================================================================
4. \2019\Moskva\summer\data\JiJin\paperCite.mat (3248)
==============================================================================
Number of vertices (n): 3248
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5722              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Average Degree = 3.52339901
```
The Pajek files are available at  https://github.com/bavla/biblio/tree/master/dat/JiJin
