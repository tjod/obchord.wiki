The public amw function computes the average molecular weight for an input molecule.  It uses a
table of average atomic weights and atomic smarts pattens.  The function consists solely of the following SQL statement:

```
Select sum(atomic_weight*ob.count_matches($1,atomic_smarts)) from oc.amw;
```

1. The ob.count_matches function uses the atomic_smarts column of the amw table to return how many of each type of atom occurs in the structure.
3. The (built-in)sum aggregate function sums up the average atomic weights stored in the atomic_weight column of the amw table.

One possible change to this function would be to modify the amw table to reflect other average atomic weights that might be needed, for example when new values become available, or if you are planning to collect samples from another planet with different average molecular weights.

It should also be clear how this function could be modified to compute an exact molecular mass by using a table of exact atomic masses.  This would be useful for projects involving mass spectroscopy, for example.