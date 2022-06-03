The precomputation time of the ogc:contains currently grows non-linearly with the size of the data set, which shouldn't be the case. We are investigating the problem.

# Example precomputation times

PBF files downloaded from https://download.geofabrik.de . The data for baden-wuerttemberg is around 4 times larger than that of freiburg-regbez. The data of germany is around 7.5 times larger than that of baden-wuerttemberg and around 30 times larger than that of freiburg-regbez. The time to compute the regular triples indeed grows linearly, as one would expect. But the time to compute the `ogc:contains` triples grows super-linearly, and quite strongly so.

| Dataset | nodes, ways, rels | regular triples | contains triples | ways-contained-in-area triples |
| :------ | ----------------- | --------------- | ---------------- | ------------------------------ |
| *freiburg-regbez*    | 0.6M, 1.9M,  37K | 0.4min | 0.4min | 0.25min |
| *baden-wuerttemberg* | 2.2M, 8.0M, 118K | 1.5min |  17min |   14min |
| *germany*            |  16M,  59M, 742K |  12min | 400min |  300min |

# Where does the time go?

Optionally, the code can be made to output "statistic triples" for each way-in-area comparison done during the `ogc:contains` precomputation. 
Here are a number of observations from a quick analysis of these triples:

1. The number of these triples correlates well with the number reported in the `osm2rdf` log. Here is a query (on a test instance, which might not be up permanently) that produces one line for each way-in-area comparison: https://qlever.cs.uni-freiburg.de/osm-test/fvl8Ce . On baden-wuerttemberg, there are 11M such comparisons, so only 1.4 comparisons per way on average.

2. The total sum of these times is only around 4min: https://qlever.cs.uni-freiburg.de/osm-test/YNIg1E . So the average time per comparison is 20µs. *TODO: where are the other 10 minutes spent if not in the comparisons?*

3. Most of the total comparison time is spent on the *cheaper* comparisons: https://qlever.cs.uni-freiburg.de/osm-test/B9zLmH (histogram with "usec div 10" bins) and https://qlever.cs.uni-freiburg.de/osm-test/3gXoQh (histogram with "usec" bins). On the average, these "cheap" comparison compare ways with few nodes to areas with a medium number of nodes.

4. Most of the total comparison time is spent on comparisons of ways that are only compared against very few areas: https://qlever.cs.uni-freiburg.de/osm-test/MCTHl8 . Note that this is what we would hope for with our DAG approach: we check each way against one or two "minimal areas" (which don't include smaller areas) and if it's contained in one of them, then we know that it's also contained in all areas containing that area.