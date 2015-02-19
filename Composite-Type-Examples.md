[openChord Composite Types](openChord Composite Types) are used to contain multiple columns of data, typically output by openChord, openBabel or rdkit functions.  The following SQL statements illustrate this.  These refer to tables in the [chembl database, available online.](https://www.ebi.ac.uk/chembl/downloads)

### atom

The ob.atoms function shows various attributes of the atoms in an input structure, returning
a composite type: atom

     Select ob.atoms(molfile, 'mol') From compound_structures Where molregno = 146;

      (1,N,7,12.0167,-0.2542,0,0,-0.321465657618)
      (2,C,6,12.7417,0.9875,0,0,0.135724744029)
      (3,C,6,11.3042,0.1708,0,0,0.0988441060645)
      (4,C,6,10.5833,-0.2417,0,0,0.169713289757)
      (5,C,6,11.3042,0.9958,0,0,0.0602968528834)
     ... total 26 rows

To more easily see the components, use this type of syntax;

    With atoms As (Select ob.atoms(molfile, 'mol') From compound_structures Where molregno = 146)
      Select (atoms).* From atoms;

      id | name | atomic_number |    x    |    y    | z | formal_charge | partial_charge  
     ----+------+---------------+---------+---------+---+---------------+-----------------
       1 | N    |             7 | 12.0167 | -0.2542 | 0 |             0 | -0.321465657618
       2 | C    |             6 | 12.7417 |  0.9875 | 0 |             0 |  0.135724744029
       3 | C    |             6 | 11.3042 |  0.1708 | 0 |             0 | 0.0988441060645
       4 | C    |             6 | 10.5833 | -0.2417 | 0 |             0 |  0.169713289757
       5 | C    |             6 | 11.3042 |  0.9958 | 0 |             0 | 0.0602968528834
     ... total 26 rows

### map_set

The ob.map_set function maps atoms from one structure to those in another, returning a
composite type, also called map_set.  The ob.map_set function is most often
used for identical structures stored in different formats, and therefore different atom
orders.  This shows how the atoms in the molfile representation of ofloxacin in Chembl maps
to the canonical smiles representation.

    With map As (Select ob.map_set(molfile, 'mol', canonical_smiles, 'smi', 1)
     From compound_structures Where molregno = 146)
      Select (map_set).a As molfile, (map_set).b As smiles From map Order By smiles;

     molfile | smiles 
    ---------+--------
          26 |      1
          14 |      2
          17 |      3
           9 |      4
           4 |      5
     ... total 26 rows

You might instead use the `_**Order By molfile**_` clause in the above example.