# Koda WJ

```
wdir <- "C:/Users/markb/OneDrive/Vlado/Pajek/Novi fajli/Journal"

setwd(wdir)
jt <- 64284; jf <- 57422 #jt = num of vertices, jf = rows
nj <- jt-jf #nj = število stolpcev - revij
#prebremo imena revij
A <- read.table("WJ.net",skip=jf+3,nrows=nj-1,stringsAsFactors=FALSE) #preskočili smo 57423, ker je bilo *****
head(A) #probamo zajeti vse revije
tail(A)
dim(A)
min(A$V1)
max(A$V1)

V <- A$V1; T <- A$V2 #T = imena revij
firstCh <- function(x) ifelse(nchar(x)>0,substr(x,1,1),"€")
twoCh <- function(x) substr(x,1,2)
firstChs <- function(x) paste(firstCh(strsplit(x," ")[[1]]),collapse="")
twoChs <- function(x) paste(twoCh(strsplit(x," ")[[1]]),collapse="")
K1 <- sapply(T,firstChs); #enoznačne kode
K2 <- sapply(T,twoChs) #dvoznačne kode
J <- data.frame(i=1:length(T),V,one=K1,two=K2)
head(J)
dim(J) #pogledam koliko razlicnih revij je
tail(J)

K <- paste(K1,K2,sep=":"); k <- order(K)
K1o <- c(as.vector(K1[k]),"sentinel"); K2o <- as.character(K2[k])
Ino <- V[k]; To <- as.character(T[k]); Ko <- c(K[k],"sentinel")
nr <- nj

head(T)
which("*****" == T)
head(Ko)

Ko[1:50]
F <- read.table("windeg.vec",skip=1,stringsAsFactors=FALSE)$V1
tail(F)
length(F)
w <- F[57424:64284]
t <- table(w)
t
m <- which(w>=200)
length(m)
m


code <- new.env(hash=TRUE,parent=emptyenv())
for(r in 1:nj){
  if(!exists(K[r],env=code,inherits=FALSE)) assign(K[r],list(i=0,n=0,m=0),env=code)
  L <- get(K[r],env=code,inherits=FALSE)
  if(L$n < F[r]){L$i <- r; L$m <- L$n; L$n <- F[r]; assign(K[r],L,env=code)
  }else if(L$m < F[r]){L$m <- F[r]; assign(K[r],L,env=code)}
}

nr <- nj+1
L$i <- nr; L$n <- L$m <- 0; assign("sentinel",L,env=code)
Fo <- F[k] 

jour <- file("journalK20.csv","w")
key <- "****"; list <- FALSE; OK <- FALSE
for(r in 1:nr){
  L <- get(Ko[r],env=code,inherits=FALSE)
  if(Ko[r]==key){
    if(OK){list <- TRUE
    if(Fo[r-1]>2) cat(r-1,Ino[r-1],Fo[r-1],K2o[r-1],To[r-1],"\n",sep="|",file=jour)
    }
  } else {
    OK <- (L$n >= 20)&&(L$m > 2)
    if(list&&(Fo[r-1]>2)) cat(r-1,Ino[r-1],Fo[r-1],K2o[r-1],To[r-1],"\n",sep="|",file=jour)
    list <- FALSE; key <- Ko[r]}
}
close(jour)
```