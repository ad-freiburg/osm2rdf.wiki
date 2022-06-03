The precomputation time of the ogc:contains currently grows non-linearly with the size of the data set, which shouldn't be the case. We are investigating the problem.

# Example precomputation times

PBF files downloaded from https://download.geofabrik.de . Ba-Wue is around 4 times larger than Freiburg. Germany is around 7.5 times larger than Ba-Wue and around 30 times larger than Freiburg. The time to compute the regular triples indeed grows linear, as one would expect. But the time to compute the ogc:contains triples grows super-linearly, and quite strongly so.

| Dataset | nodes, ways, rels | regular triples | contains triples | ways-contained-in-area triples |
| :------ | ----------------- | --------------- | ---------------- | ------------------------------ |
| *freiburg-regbez*    | 0.6M, 1.9M,  37K | 0.4min | 0.4min | 0.25min |
| *baden-wuerttemberg* | 2.2M, 8.0M, 118K | 1.5min |  17min |   14min |
| *germany*            |  16M,  59M, 742K |  12min | 400min |  300min |