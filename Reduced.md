# WA 

```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Scientometrics\Data\WoS2Pajek\WA.net [2-Mode] (697225)
==============================================================================
Number of vertices (n): 697225
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                548179              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              19071              0
----------------------------------------------------------

2-Mode Network: Rows=484667, Cols=212558
Density [2-Mode] = 0.00000532
Average Degree = 1.57245939

```
Make constant partition with the 2nd number (212558) (value = 1)
Open DC_bin.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
```
==============================================================================
3. Fusion of C2 and C1 (697225)
==============================================================================
Dimension: 697225
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    461371   66.1725    461371   66.1725 ABDELAAL_A(2016)2:2015037
         1     23296    3.3412    484667   69.5137 CHENG_T(2013)52:1630
         2    212558   30.4863    697225  100.0000 SAID_H
 ----------------------------------------------------------------
       Sum    697225  100.0000
```
Extract subnetwork according to partition
```
==============================================================================
Info on 2-Mode Network 2. Extracting N1 according to C3 [1-*] (235854)
==============================================================================
Number of vertices (n): 235854
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 86808              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              19071              0
----------------------------------------------------------
```
Network - 2-mode networks - Partition into 2 modes
```
==============================================================================
5. 2-Mode partition of N2 (235854)
==============================================================================
Dimension: 235854
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     23296    9.8773     23296    9.8773 CHENG_T(2013)52:1630
         2    212558   90.1227    235854  100.0000 SAID_H
 ----------------------------------------------------------------
       Sum    235854  100.0000
```
Binarise partition (1)
```
==============================================================================
6. Binarized C5 [1] (235854)
==============================================================================
Dimension: 235854
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    212558   90.1227    212558   90.1227 SAID_H
         1     23296    9.8773    235854  100.0000 CHENG_T(2013)52:1630
 ----------------------------------------------------------------
       Sum    235854  100.0000
```
Network - Input degree partition 
```
==============================================================================
7. Input Degree Partition of N2 (235854)
==============================================================================
Dimension: 235854
The lowest value:    0
The highest value: 361

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    201935   85.6186    201935   85.6186 CHENG_T(2013)52:1630
         1     20925    8.8720    222860   94.4907 SAID_H
-----
```
Indegree + Binarized - Max of 

```
==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C8 [1-*] (57215)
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
Max of 2 partitions    
Operations - Network + Partition - Extract subnetwork      
Save network as `WAr`

# WJ    
```
==============================================================================
Info on 2-Mode Network 4. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Scientometrics\Data\WoS2Pajek\WJ.net [2-Mode] (526300)
==============================================================================
Number of vertices (n): 526300
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                498394              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12856              0
----------------------------------------------------------

2-Mode Network: Rows=484667, Cols=41633
Density [2-Mode] = 0.00002470
Average Degree = 1.89395402
```
Make constant partition with the 2nd number (41633) (value = 1)
Open DC_bin.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
```
==============================================================================
12. Fusion of C2 and C11 (526300)
==============================================================================
Dimension: 526300
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    461371   87.6631    461371   87.6631 ABDELAAL_A(2016)2:2015037
         1     23296    4.4264    484667   92.0895 CHENG_T(2013)52:1630
         2     41633    7.9105    526300  100.0000 *****
 ----------------------------------------------------------------
       Sum    526300  100.0000
```
Extract subnetwork according to partition
```
==============================================================================
Info on 2-Mode Network 5. Extracting N4 according to C12 [1-*] (64929)
==============================================================================
Number of vertices (n): 64929
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 37023              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12856              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=41633
Density [2-Mode] = 0.00003817
Average Degree = 1.14041491
```
Network - 2-mode networks - Partition into 2 modes
```
==============================================================================
14. 2-Mode partition of N5 (64929)
==============================================================================
Dimension: 64929
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     23296   35.8792     23296   35.8792 CHENG_T(2013)52:1630
         2     41633   64.1208     64929  100.0000 *****
 ----------------------------------------------------------------
       Sum     64929  100.0000
```
Binarise partition (1)
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     41633   64.1208     41633   64.1208 *****
         1     23296   35.8792     64929  100.0000 CHENG_T(2013)52:1630
 ----------------------------------------------------------------
       Sum     64929  100.0000
```
Input degree partition     
Max of 2 partitions     
Operations - Network + Partition - Extract subnetwork      
Save network as `WJr`   
```
==============================================================================
Info on 2-Mode Network 6. Extracting N5 according to C17 [1-*] (29412)
==============================================================================
Number of vertices (n): 29412
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 37023              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12856              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=6116
Density [2-Mode] = 0.00025985
Average Degree = 2.51754386
```

# WK 
```
==============================================================================
Info on 2-Mode Network 7. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Scientometrics\Data\WoS2Pajek\WK.net [2-Mode] (507905)
==============================================================================
Number of vertices (n): 507905
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                436377              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              56678              0
----------------------------------------------------------

2-Mode Network: Rows=484667, Cols=23238
Density [2-Mode] = 0.00003875
Average Degree = 1.71834103
```
Make constant partition with the 2nd number (23238) (value = 1)
Open DC.clu - 1st partition
Constant partition - 2nd partition
Fuse partitions
```
==============================================================================
20. Fusion of C2 and C19 (507905)
==============================================================================
Dimension: 507905
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    461371   90.8381    461371   90.8381 ABDELAAL_A(2016)2:2015037
         1     23296    4.5867    484667   95.4247 CHENG_T(2013)52:1630
         2     23238    4.5753    507905  100.0000 anterior
 ----------------------------------------------------------------
       Sum    507905  100.0000
```
Extract subnetwork according to partition    
```
==============================================================================
Info on 2-Mode Network 8. Extracting N7 according to C20 [1-*] (46534)
==============================================================================
Number of vertices (n): 46534
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                436377              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              56678              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=23238
Density [2-Mode] = 0.00080609
Average Degree = 18.75518975
```
Network - 2-mode networks - Partition into 2 modes      
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     23296   50.0623     23296   50.0623 CHENG_T(2013)52:1630
         2     23238   49.9377     46534  100.0000 anterior
 ----------------------------------------------------------------
       Sum     46534  100.0000
```
Binarise partition (1)    
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     23238   49.9377     23238   49.9377 anterior
         1     23296   50.0623     46534  100.0000 CHENG_T(2013)52:1630
 ----------------------------------------------------------------
       Sum     46534  100.0000
```
Input degree partition     
Max of 2 partitions      
```
==============================================================================
Info on 2-Mode Network 9. Extracting N8 according to C25 [1-*] (46534)
==============================================================================
Number of vertices (n): 46534
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                436377              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              56678              0
----------------------------------------------------------

2-Mode Network: Rows=23296, Cols=23238
Density [2-Mode] = 0.00080609
Average Degree = 18.75518975
```
Save as `WKr`   