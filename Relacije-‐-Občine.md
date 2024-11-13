1. Export vsakega od sheetov v CSV
2. zdruzim iste tematike za relacije vlak in bus, dodam stevilke za relacije (1 = vlak, 2 = bus) in shranim datoteke kot CSV
3. preveri kako iz excela naredim da ni csv
4. pozenes spodnjo kodo v Rju

"""
source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")

#Navodila: https://github.com/bavla/Rnet/tree/master/R

wdir <- "C:/Users/markb/OneDrive/Vlado/obcina celje"

setwd(wdir)

P <- read.csv2("relacije.csv", header=FALSE)

head(P)

colnames(P) <- c("Od", "Do", "Prevoz")

S <- c(P$Od, P$Do)
s <- factor(S)

lab <- levels(s)
lab

u <- factor(P$Od, levels=lab)
v <- factor(P$Do, levels = lab)

uvLab2net(lab,u,v,P$Prevoz,Net="Pajek.net",dir=TRUE)
"""

5. Odpres pajek datoteko v editorju in dodas 
*Arcs :2 "bus"
13 41 2  
13 76 2  
13 4 2  
13 41 2  
13 38 2  
13 68 2  
*Arcs :1 "vlak"

6. Pozenes Pajka in odpres ini file -> vse nastavitve so tam
7. 
