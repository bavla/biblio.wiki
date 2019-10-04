# Authors 

`WAr`    
```
==============================================================================
Info on 2-Mode Network 3. WAr (57215)
==============================================================================
Number of vertices (n): 57215
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 86808              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              19071              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=33919
Density [2-Mode] = 0.00010986
Average Degree = 3.03444901
```
Multiple lines - Single line    
```
==============================================================================
Info on 2-Mode Network 13. Simplification (Single Line) of N3 (57215)
==============================================================================
Number of vertices (n): 57215
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 67737              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=33919
Density [2-Mode] = 0.00008572
Average Degree = 2.36780565
```
Indegree   
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     23345                    181.0000   BORNMANN_L
         2     23399                    167.0000   GLANZEL_W
         3     23440                    161.0000   THELWALL_M
         4     24978                    139.0000   HO_Y
         5     23425                    127.0000   LEYDESDO_L
         6     23350                    126.0000   EGGHE_L
         7     31482                    123.0000   [ANONYMO_
         8     23405                    117.0000   ROUSSEAU_R
         9     23402                    108.0000   LIU_Y
        10     23463                    107.0000   ABRAMO_G
        11     23464                    103.0000   D'ANGELO_C
        12     23407                    102.0000   ZHANG_Y
        13     29300                    101.0000   WRIGHT_J
        14     23390                    100.0000   WANG_X
        15     23330                     88.0000   LI_J
        16     23485                     87.0000   WANG_J
        17     27283                     84.0000   SCHUBERT_A
        18     24343                     84.0000   WANG_Y
        19     23536                     84.0000   CHEN_Y
        20     24556                     83.0000   GUPTA_B
        21     24450                     79.0000   LIU_J
        22     23357                     79.0000   MOED_H
        23     23506                     77.0000   VANRAAN_A
        24     23435                     72.0000   ZHANG_J
        25     23335                     72.0000   LI_Y
        26     23389                     71.0000   VANLEEUW_T
        27     23401                     70.0000   LARIVIER_V
        28     23545                     69.0000   LI_X
        29     25597                     68.0000   GRONEBER_D
        30     24397                     68.0000   ALEIXAND_R
--------------------------------------------------------
Sum (all values):                     67737.0000
```
## Second collaboration network - collaborativeness 

Macro for network is norm2.mcr     
When we use it, we should choose the number of rows, which is in our case (23296)

WArSimpl Network: 
Transpose - select as 1st netw 
Normalize (by norm2.mcr) -- Select it as 2nd netw      
Networks - Multiply Networks -> Cn      

## Collaborativeness index
move the diagonal of Cn to a vector (get loops) = total contribution (in sense of fractional approach)

self-sufficiency [v] = total [v] (total contribution) / indegree [v] (author`s N of works)     
```
select the WAr Simpl
Network/Create Vector/Centrality/Degree/Input
Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
Operations/Vector+Partition/Extract SubVector [2]
File/Vector/Change Label [author's total N of works]
- select the Total contribution vector as First
- select the author's total N of works vector as Second
Vectors/Divide (First/Second)
File/Vector/Change Label [self-sufficiency]
collaborativeness = 1 - self-sufficiency
```
```
select the Collaboration Cn network
Vector/Create Constant Vector 
   Constant [1.0000] vector (33919) - по 1.0000 
select the self-sufficiency vector as Second
Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
File/Vector/Change Label [collaborativeness]
```
Ordering

Order by Total contribution:
```
select the Total (self) contribution vector
Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
Permutation/Mirror Permutation - сделали их на первых местах 
Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
File/Network/Change Label: Reordered Collaboration 2 [Cn]]
...
select Vector Total contribution      
Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора self-contribution 
File/Vector/Change Label [Ordered self-contribution]
...
select the author's total N of works vector 
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered total N]
...
select the collaborativeness vector 
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativness]
...
the result is a table of 
- ordered total contribution 
- ordered total N of works 
- ordered collaborativeness
Save them as vectors 
Save the reordered network    
Insert into Excel