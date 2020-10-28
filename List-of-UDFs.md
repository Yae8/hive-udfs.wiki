This page is a list of UDFs.

## Set

### SetUnion

The function returns a set (arrays) that contains all items from the two sets (arrays).
```
hive> SELECT set_union(array(1,2,3), array(1,3,5));
[1,2,3,5]
```

### SetDifference

The function returns a set (arrays) that contains the difference between two sets (arrays).
```
hive> SELECT set_difference(split('this is a example', ' '), split('this is a string', ' '));
["example"]
```

### SetIntersection

The function returns a set (arrays) that contains the similarity between two sets (arrays).
```
hive > SELECT set_intersection(array(3,6,9,12,15), array(2,4,6,8,10,12,14));      
[6,12]
```
