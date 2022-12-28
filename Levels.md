Work in progress, ESA level data vs SSSV:

| DataType | Extension | Description | SSSV vs ESA |
|:--------:|:---------:|:------------|:------------|
| 0  | cob | objects (**c ob**jects) | same data but file is padded |
| 1  | can | animals (**c an**inals) | same data but file is padded + endian swapped |
| 2  | joi | link objects/animals together? | same data but file is padded  + endian swapped |
| 3  |  -  | end of data?                   | n/a  |
| 4  | cmd | particles? c-md?               | same |
| 5  | rng | ?                              | same data but file is padded |
| 6  | paf | waypoints/pathfinder           | same data but file is padded |
| 7  | cha | dynamic objects (ropes), c-ha? | same data but file is padded |
| 8  |  -  | ignored                        | n/a |
| 9  | map | map data (D_803C0740)          | taken from EU ROM |
| 10 |  -  | ?                              | n/a
| 11 | mat | lookup table for material?     | same |
| 12 | dat | ?                              | same |
| 13 | cam | ?                              | same data but file is padded 
| 14 |  -  | ?                              | n/a
| 15 |  -  | ?                              | n/a