# Distributions by years

```
setwd("C:/Users/batagelj/Documents/papers/2019/SNA/X/nets")
# setwd("C:/Users/batagelj/Documents/papers/2019/Moskva/summer/data/Xmetrics")
year <- read.csv("year.clu",header=FALSE,skip=2,colClasses = "character")$V1
y <- as.integer(year) 
f <- table(y)
ff <- f[285:354]
yy <- as.integer(names(ff))
F <- as.vector(ff)
plot(yy,F,pch=16,xlab="year",ylab="freq")
dump(c("ff"),"allYear.R")
DC <- read.csv("DC_bin.clu",header=FALSE,skip=2,colClasses="integer")$V1
# DC <- read.csv("DC.clu",header=FALSE,skip=2,colClasses="integer")$V1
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
