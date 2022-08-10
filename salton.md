# Salton cosine index

D = diag(1/max(1,sqrt(diag(N,v)))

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

n is the number of nodes in the network Co.