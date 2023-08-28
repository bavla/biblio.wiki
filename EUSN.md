# EUSN 2023

### Normalizacija
* preberem omrezje WAr
* info, pogledam stevilo vrstic
* pozenem macro norma2.mcr - vnesem stevilo vrstic

Kako dobim Cn
* transponiram normalizirano omrežje - Netwrok/Two Mode/Transpose Two mode
* izbrem transponirano in normalizirano omrežje
* pomnožim omrežji - Networks/Multiply Networks

Sodelovalnost(a) = 1- weighted degree(a)/degree(a)
* izberem normalizirano omrežje WAr
* Network/Two mode network/Partition into 2 modes, da dobimo avtorje in dela 
* Degree (a) - Network/Vector/Degree/Input
* Izrežem avtorje - Izberemo degree in partition Operations/Vector + Partition
* weighted degree (a) - Network/Vector/Weighted Degree/Input
* Izrežem avtorje - Izberemo weighted degree in partition Operations/Vector + Partition
* izberem oba vektorja in ju delim - Vectors/Divide
* vektor pomnožim z -1 - Vecgtor/Transform/Multiply by -1
* dodam +1 in dobim vrednost sodelovalnosti - Vector/Transform/Add constant/1
* izberem omrežje sodelovanja, zato da so vidna imena avtorjev

Izdelava tabele
* izberem Degree vector, po katerem hocem urejati - Vector/Make Permutation - to naredim samo za degree, po katerem bodo vsi urejeni!
* za obratni vrstni red (padajoči) izberem - Permutation/Mirror Permutation (naredi padajoče)
* izberem spet Degree in permutacijo - Operations/Vector + Permutation/Reorder Vector
* Še 2x ponovim za Weighted dgeree in soeldoivalnost

### Avtorji glede na sodelovanje produktivnost
'''
 	Rank    Sodelovalnost	Weighted degree  Degree   Id
--------------------------------------------------------
         1     0.580693670	38.995488722      93.0000   KRIEGER_J
         2     0.487718009	41.494841270      81.0000   DUCKWORT_A
         3     0.621779732	29.879401154      79.0000   [ANONYMO
         4     0.751688968	16.388528139      66.0000   BERG-SOR_I
         5     0.754371760	13.263924964      54.0000   BERLIN_O
         6     0.129078014	40.933333333      47.0000   BERNETT_H
         7     0.588957902	18.907936508      46.0000   BOLLING_H
         8     0.709856684	12.766305916      44.0000   BRICHFOR_M
         9     0.737734488	11.277417027      43.0000   CHAPPELE_E
        10     0.738431638	10.462734488      40.0000   EGGERS_E
        11     0.109544695	33.837301587      38.0000   GROSSET_Y
        12     0.310060060	25.527777778      37.0000   GUTTMANN_A
        13     0.774406458	8.121367521       36.0000   HEIMERZH_P
        14     0.446405523	19.929401154      36.0000   HARDMAN_K
        15     0.481204906	17.120238095      33.0000   HERZOG_M
        16     0.730097512	8.906782107       33.0000   INTERNAT_H
        17     0.528250244	14.624242424      31.0000   KREBS_H
        18     0.287596006	22.084523810      31.0000   KEYS_B
        19     0.763126566	7.106203008       30.0000   KRUGER_M
        20     0.310344828	20      	  29.0000   KRUGER_A
        21     0.429761905	15.966666667      28.0000   LIPPE_G
        22     0.607187555	10.998748474      28.0000   LARGE_D
        23     0.082304527	24.777777778      27.0000   OWEN_D
        24     0.538227513	12.467857143      27.0000   NIELSEN_N
        25     0.057407407	25.450000000      27.0000   MILLERMA_G
        26     0.379894180	16.742857143      27.0000   MANDELL_R
        27     0.168062904	22.462301587      27.0000   LUCAS_J
        28     0		26      	  26.0000   RAIOLA_G
        29     0.620787546	9.859523810       26.0000   PHILLIPS_B
        30     0.059829060	24.444444444      26.0000   PFISTER_G
        31     0.644666667	8.883333333       25.0000   YTTERGRE_L
        32     0.266474747	18.338131313      25.0000   KOC_H
        33     0.746972703	6.072655123       24.0000   AYGUL_A
        34     0.515873016	11.619047619      24.0000   AYDOS_L
        35     0.348214286	15.642857143      24.0000   AYCAN_K
        36     0.251074735	17.974206349      24.0000   ARINC_K
        37     0.757423942	5.821825397       24.0000   ACIKEL_C
        38     0.398067633	13.844444444      23.0000   BRIAN_S
        39     0.094202899	20.833333333      23.0000   BILGE_M
        40     0.326708075	15.485714286      23.0000   BENCTEUX_P
        41     0.423188406	13.266666667      23.0000   BALDI_S
        42     0.393127706	13.351190476      22.0000   CARROLL_C
        43     0.031746032	20.333333333      21.0000   SANAL_H
        44     0.038095238	20.200000000      21.0000   PERCIN_S
        45     0.524489796	9.985714286       21.0000   OZGONUL_E
        46     0.035714286	20.250000000      21.0000   OOMMEN_A
        47     0.153174603	17.783333333      21.0000   MC_A
        48     0.546107332	9.531746032       21.0000   FOX_E
        49     0.072562358	19.476190476      21.0000   CINAR_C
        50     0.384523810	12.309523810      20.0000   KUNST-_G
        51     0.467696609	10.646067821      20.0000   HANTAU_C
        52     0.306666667	13.866666667      20.0000   NARCIS_N
        53     0.270833333	14.583333333      20.0000   CRISTINA_H
        54     0.424868421	11.502631579      20.0000   CRISTINA_N
        55     0.512896825	9.742063492       20.0000   CEZAR_H
        56     0.465416667	10.691666667      20.0000   VANDEN_T
        57     0.040000000	19.200000000      20.0000   UZ_A
        58     0.323690476	13.526190476      20.0000   SONMEZ_G
        59     0.545654762	9.086904762       20.0000   SEVIM_Y
        60     0.090000000	18.200000000      20.0000   SCHUURMA_A
'''



