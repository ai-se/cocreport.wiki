#### Here are the results using MRE comparing LOC, COCOMO and COCONUT with the average of the productivity (Effort/FP) then multiplying by the FP estimate of a project needing a cost estimate(represented as PROD). As seen below, the results show that PROD is definitely not as good as the other models.

### NASA10
```
rank ,                   name ,    med   ,  iqr 
----------------------------------------------------
1 ,                COCONUT ,   37 ,   19 ( *             |              ), 0.25,  0.37,  0.44
1 ,                COCOMO2 ,   43 ,   35 ( *             |              ), 0.25,  0.43,  0.60
2 ,                   LOC3 ,   50 ,   96 (--*--          |              ), 0.20,  0.50,  1.16
2 ,                   LOC1 ,   68 ,   43 ( --*           |              ), 0.33,  0.68,  0.76
3 ,                   PROD ,   92 ,   87 ( ---*          |              ), 0.42,  0.92,  1.29
```

### COC05
```
rank ,                   name ,    med   ,  iqr 
----------------------------------------------------
1 ,                COCOMO2 ,   46 ,  134 (*              |              ), 0.20,  0.46,  1.54
1 ,                   LOC1 ,   53 ,   95 (*              |              ), 0.30,  0.53,  1.25
1 ,                COCONUT ,   63 ,   38 (*              |              ), 0.38,  0.63,  0.76
1 ,                   LOC3 ,   65 ,  100 (*              |              ), 0.22,  0.65,  1.22
2 ,                   PROD ,  173 ,  673 (*              |              ), 0.61,  1.73,  7.34
```

### NASA93
```
rank ,                   name ,    med   ,  iqr 
----------------------------------------------------
1 ,                COCONUT ,   36 ,   37 (*              |              ), 0.16,  0.36,  0.53
1 ,                COCOMO2 ,   39 ,   39 (*              |              ), 0.21,  0.39,  0.60
2 ,                   LOC1 ,   59 ,   57 (*              |              ), 0.31,  0.59,  0.88
2 ,                   LOC3 ,   75 ,  102 (*              |              ), 0.28,  0.75,  1.30
3 ,                   PROD ,  195 ,  539 (*-             |              ), 0.52,  1.95,  5.91
```

### COC81
```
rank ,                   name ,    med   ,  iqr 
----------------------------------------------------
1 ,                COCOMO2 ,   32 ,   33 (*              |              ), 0.21,  0.32,  0.54
1 ,                COCONUT ,   33 ,   42 (*              |              ), 0.12,  0.33,  0.54
2 ,                   LOC1 ,   80 ,  100 (*              |              ), 0.60,  0.80,  1.60
2 ,                   LOC3 ,   85 ,  235 (*              |              ), 0.54,  0.85,  2.89
3 ,                   PROD ,  114 ,  279 (*              |              ), 0.51,  1.14,  3.30
