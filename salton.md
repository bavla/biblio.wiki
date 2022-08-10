# Salton cosine index

https://en.wikipedia.org/wiki/Cosine_similarity

https://www.sciencedirect.com/science/article/pii/S0378873321000630

## Standard Salton cosine index

If all diagonal entries of the matching matrix/network Co are positive the Salton matrix can be computed as follows:

D = diag(1/sqrt(Co[v,v]))

S = D * Co * D

n is the number of nodes in the network Co.
```
select/read projection network Co
Network/Create Vector/Get loops = V1
Vector/Transform/Absolute+Sqrt
Vector/Transform/Invert = V3; D = diag(V3)
Operations/Network+Vector/Vector#Network/Output = D * Co
Operations/Network+Vector/Vector#Network/Input = (D * Co) * D 
```

## Salton cosine index from coappearance matrix with isolates

In a network with isolates (works without an author in WA network) the corresponding rows and columns in the matrix Co are null. To avoid the division by zero we define

D = diag(1/max(1,sqrt(Co[v,v])))

S = D * Co * D

```
select/read projection network Co
Network/Create Vector/Get loops = V1
Vector/Create Constant Vector [n,1] = V2
select V1 as Second vector
Vectors/Max(First,Second)
Vector/Transform/Absolute+Sqrt
Vector/Transform/Invert = V3; D = diag(V3)
Operations/Network+Vector/Vector#Network/Output = D * Co
Operations/Network+Vector/Vector#Network/Input = (D * Co) * D 
```


