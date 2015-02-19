[openChord Composite Types](openChord Composite Types) are used to contain multiple columns of data, typically output by openChord, openBabel or rdkit functions.  The following SQL statements illustrate this.  These refer to tables in the [chembl database, available online.](https://www.ebi.ac.uk/chembl/downloads)

     Select ob.atoms(molfile, 'mol') From compound_structures Where molregno = 146;

      (1,N,7,12.0167,-0.2542,0,0,-0.321465657618)
      (2,C,6,12.7417,0.9875,0,0,0.135724744029)
      (3,C,6,11.3042,0.1708,0,0,0.0988441060645)
      (4,C,6,10.5833,-0.2417,0,0,0.169713289757)
      (5,C,6,11.3042,0.9958,0,0,0.0602968528834)
     ... total 26 rows

To more easily see the components, use this type of syntax;

    chembl_15=> With atoms As (Select ob.atoms(molfile, 'mol') From compound_structures Where molregno = 146) Select (atoms).* From atoms;

 id | name | atomic_number |    x    |    y    | z | formal_charge | partial_charge  
----+------+---------------+---------+---------+---+---------------+-----------------
  1 | N    |             7 | 12.0167 | -0.2542 | 0 |             0 | -0.321465657618
  2 | C    |             6 | 12.7417 |  0.9875 | 0 |             0 |  0.135724744029
  3 | C    |             6 | 11.3042 |  0.1708 | 0 |             0 | 0.0988441060645
  4 | C    |             6 | 10.5833 | -0.2417 | 0 |             0 |  0.169713289757
  5 | C    |             6 | 11.3042 |  0.9958 | 0 |             0 | 0.0602968528834
  6 | C    |             6 | 12.7417 |  0.1583 | 0 |             0 |  0.085853039803
