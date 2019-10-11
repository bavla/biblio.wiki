# Distributions by years

```
setwd("C:/Users/batagelj/Documents/papers/2019/SNA/X/nets")
year <- read.csv("year.clu",header=FALSE,skip=2,colClasses = "character")$V1
y <- as.integer(year) 
f <- table(y)
ff <- f[285:354]
yy <- as.integer(names(ff))
F <- as.vector(ff)
plot(yy,F,pch=16,xlab="year",ylab="freq")
dump(c("ff"),"allYear.R")
DC <- read.csv("DC_bin.clu",header=FALSE,skip=2,colClasses="integer")$V1
table(DC)

yr <- y[DC==1]
fr <- table(yr)
fs <- fr[90:159]
ys <- as.integer(names(fs))
Fs <- as.vector(fs)
plot(ys,Fs,pch=16,xlab="year",ylab="freq")
Y <- ys[1:64]
F <- Fs[1:64]
model <- nls(F~c*a^(Y-1950),start=list(c=5,a=1.2))
lines(Y,predict(model,list(x=Y-1950)),col="red",lw=2)
```

![Hits per year distribution](https://github.com/bavla/biblio/blob/master/xmetrics/pics/hitsYear.png)

https://github.com/bavla/biblio/blob/master/xmetrics/pics/hitsYear.pdf

```
> model
Nonlinear regression model
  model: F ~ c * a^(Y - 1950)
   data: parent.frame()
    c     a 
6.094 1.090 
 residual sum-of-squares: 46453

Number of iterations to convergence: 16 
Achieved convergence tolerance: 2.132e-07
> log(2)/log(1.090)
[1] 8.043232
```

The distribution from 1950 till 2013 fits the exponential model $c \cdot a^{year−1950)$, where a = 1.090, and c = 6.094.
The obtained values show that the number of works doubles every 8 years (log(2)∕ log(1.090) = 8.043232).

# Number of authors (percentages)

In the file `year.clu` there are some nonnumerical entries. I converted them to 0s using R
```
> setwd("C:/Users/batagelj/Documents/papers/2019/SNA/X/nets")
> year <- read.csv("year.clu",header=FALSE,skip=2,colClasses = "character")$V1
> y <- as.integer(year)
Warning message:
NAs introduced by coercion 
> sum(is.na(y))
[1] 587
> y[is.na(y)] <- 0
> sum(is.na(y))
[1] 0

clu <- file("years.clu","w")
cat("%",file=clu); n <- length(y)
cat("\n*vertices ",n,"\n",file=clu)
for(v in 1:n) cat(y[v],"\n",file=clu)
close(clu)
```
In Pajek I created partitions `yearR.clu` and `AuthROut.clu` needed for "number of authors" analysis (see https://github.com/bavla/SocNet/wiki/NumAuthors). I first read the data into R
```
setwd("C:/Users/batagelj/Documents/papers/2019/SNA/X/nets")
v1 <- read.csv("yearR.clu",header=FALSE,skip=1,colClasses="integer")$V1
v2 <- read.csv("AuthROut.clu",header=FALSE,skip=1,colClasses="integer")$V1
```
and afterwards followed the code from  https://github.com/bavla/SocNet/wiki/NumAuthors. I made some changes in plotting the final result
```
dump(c('df'),'NumAuth.Rdata')

plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
for (k in 1:10) points(rownames(df),df[,k],col=b[k],type="l")
for (k in 1:10) text(1978+3*k,df[3*k,k],as.character(k-1),cex=0.7)
```
![Number of authors (percentages)](https://github.com/bavla/biblio/blob/master/xmetrics/pics/NA2.png)

https://github.com/bavla/biblio/blob/master/xmetrics/pics/NA2.pdf

## Dataframe

https://raw.githubusercontent.com/bavla/biblio/master/xmetrics/analysis/NumAuth.Rdata

```
> df <- dget(file='NumAuth.Rdata')
> df
```

