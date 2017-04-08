## Newman's normalization of 2-mode network

n'(N) = diag(1/max(1,outdeg(v)-1)) * N

`select/read network N`  
`Network/Create Vector/Centrality/Degree/Output`  
`Network/2-Mode Network/Partition into 2 Modes`  
`Operations/Vector+Partition/Extract Subvector [1] = V1`  
`Vector/Create Constant Vector [n1,1] = V2`  
`select V1 as First vector`  
`select V2 as Second vector`  
`Vectors/Subtract (First-Second)`  
`Vectors/Max(First,Second)`  
`Vector/Transform/Invert`  
`select network N`  
`Operations/Network+Vector/Vector#Network/Output = n'(N)'`  

