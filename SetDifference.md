# SetDifference | UDF

The function returns a set (arrays) that is the difference between two sets (arrays).

```sql
hive> SELECT set_difference(array(1,2,3), array(1,2));
[3]
```

```sql
hive> SELECT set_difference(split('this is a example', ' '), split('this is a string', ' '));
["example"]
```