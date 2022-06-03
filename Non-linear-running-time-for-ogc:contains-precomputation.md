The precomputation time of the ogc:contains currently grows non-linearly with the size of the data set, which shouldn't be the case. We are investigating the problem.

# Example precomputation times

PBF files downloaded from https://download.geofabrik.de . The data for baden-wuerttemberg is around 4 times larger than that of freiburg-regbez. The data of germany is around 7.5 times larger than that of baden-wuerttemberg and around 30 times larger than that of freiburg-regbez. The time to compute the regular triples indeed grows linearly, as one would expect. But the time to compute the `ogc:contains` triples grows super-linearly, and quite strongly so.

| Dataset              | nodes, ways, rels | regular triples | contains triples | ways-contained-in-area triples |
| :------------------- | ----------------- | --------------- | ---------------- | ------------------------------ |
| *freiburg-regbez*    |  0.6M, 1.9M,  37K |          0.5min |           0.4min |                        0.25min |
| *baden-wuerttemberg* |  2.2M, 8.0M, 118K |          1.5min |            17min |                          14min |
| *germany*            |   16M,  59M, 742K |           12min |           400min |                         300min |

# Where does the time go?

Optionally, `osm2rdf` can be made to output "statistic triples" for each way-in-area comparison done during the `ogc:contains` precomputation, which can then be queried conveniently using SPARQL.  Here are a number of observations from a quick analysis of these triples. At the bottom are two key questions that arise from this.

| Dataset              | #ways | #comp | #comp / way | time per comp | total time comp |
| :------------------- | ------| ----- | ----------- | ------------- |---------------- |
| *freiburg-regbez*    |  1.9M |  2.5M |         1.4 |          14µs |          0.6min |
| *baden-wuerttemberg* |  8.0M |   11M |         1.4 |          23µs |          4.3min |
| *germany*            |   59M |  TODO |        TODO |          TODO |            TODO |

1. The number of these triples correlates well with the number reported in the `osm2rdf` log. Here is a query (on a test instance, which might not be up permanently) that produces one line for each way-in-area comparison: https://qlever.cs.uni-freiburg.de/osm-test/fvl8Ce . On baden-wuerttemberg, there are 11M such comparisons, so only 1.4 comparisons per way on average. On freiburg-regbez, there are 2.5M such comparisons, so 1.3 comparisons per way on average..

2. On baden-wuerttemberg, the total sum of these times is only around 4min: https://qlever.cs.uni-freiburg.de/osm-test/l0jtbT . So the average time per comparison is 20µs. On freiburg-regbez, the total time is 0.5min, which gives an average of 14µsec per comparison.

3. Most of the total comparison time is spent on the *cheaper* comparisons: https://qlever.cs.uni-freiburg.de/osm-test/B9zLmH (histogram with "usec div 10" bins) and https://qlever.cs.uni-freiburg.de/osm-test/3gXoQh (histogram with "usec" bins). On the average, these "cheap" comparison compare ways with few nodes to areas with a medium number of nodes.

4. Most of the total comparison time is spent on comparisons of ways that are only compared against very few areas: https://qlever.cs.uni-freiburg.de/osm-test/MCTHl8 . Note that this is what we would hope for with our DAG approach: we check each way against one or two "minimal areas" (which don't include smaller areas) and if it's contained in one of them, then we know that it's also contained in all areas containing that area.

# Key questions that arise from this analysis

***Key question 1:*** For baden-wuerttemberg, it seems that of the 14 minutes spent on the ways-in-areas phase, only 4 minutes are spent on actual comparison (according to the statistics triples). Where are the remaining 10 minutes spent?

***Key question 2:*** The average query time for baden-wuerttemberg is 65% higher than for freiburg-regbez (23µs vs. 14µs). Does this trend continue for germany, and if yes why?