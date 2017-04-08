## normalization of 1-mode network

n(N) = diag(1/max(1,outdeg(v))) * N

`select/read WAc network`  
`Network/Create Vector/Centrality/Degree/Output`  
`Network/2-Mode Network/Partition into 2 Modes`  
`Operations/Vector+Partition/Extract Subvector [1] = V1`  
`Vector/Create Constant Vector [5695,1] = V2`  
`select V1 as Second vector`  
`Vectors/Max(First,Second)`  
`Vector/Transform/Invert`  
`Operations/Network+Vector/Vector#Network/Output = N`  


`% Normalized 1-mode network N`  
`% by Vladimir Batagelj, April 4, 2017`  
`% Output degree centrality of 3. Cite.net (5695)`  
`V 6 DEGV 3 [1] (5695)`  
`% Constant Vector`  
`V 7 CONSTANTVEC 1.0000 (5695)`  
`% Min/Max of two Vectors`  
`V 8 MAXV 7 6 (5695)`  
`% Vector with Inverse Values`  
`V 9 INV1VEC 8 (5695)`  
`% Vector # Network`  
`N 4 VECNET1 9 3 (5695)`  
`N 4 NETNAME Normalized 1-mode network N`  
`% Disposing Vector...`  
`V 6 DV  (5695)`  
`% Disposing Vector...`  
`V 7 DV (5695)`  