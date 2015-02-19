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

### atom_map

The ob.map_set function maps atoms from one structure to those in another, returning a
composite type, atom_map.  The ob.map_set function is most often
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

You might instead use the `Order By molfile ` clause in the above example.

### named_property

The ob.molfile_property function returns properties stored in a molfile using the named_property composite type.  SDF files often have tags after the molblock that contain property names and values.
For example, sdf files from pubchem have tags like these.

    <PUBCHEM_COMPOUND_CID>
    10775329

    <PUBCHEM_IUPAC_CAS_NAME>
    lithium 1-[1-(2H-tetrazol-5-yl)ethyl]benzotriazole

If a molfile containing records like these were stored in a table pubchem, the following
SQL would show them, and all the others.

    With prop As (Select ob.molfile_properties(molfile) As mp
     From pubchem Where id=10775329)
      Select (mp).* From prop;

                  name              |                       value                        | tagorder
    --------------------------------+----------------------------------------------------+----------
     MOL Chiral Flag                | 1                                                  |        1
     PUBCHEM_COMPOUND_CID           | 10775329                                           |        2
     PUBCHEM_COMPOUND_CANONICALIZED | 1                                                  |        3
     PUBCHEM_CACTVS_COMPLEXITY      | 254                                                |        4
     PUBCHEM_CACTVS_HBOND_ACCEPTOR  | 6                                                  |        5
     PUBCHEM_CACTVS_HBOND_DONOR     | 1                                                  |        6
     PUBCHEM_CACTVS_ROTATABLE_BOND  | 2                                                  |        7
     PUBCHEM_IUPAC_OPENEYE_NAME     | lithium 1-[1-(2H-tetrazol-5-yl)ethyl]benzotriazole |        9
     PUBCHEM_IUPAC_CAS_NAME         | lithium 1-[1-(2H-tetrazol-5-yl)ethyl]benzotriazole |       10
    ... and many more

### query

The ob.query function is used to prepare a query smiles for use in superstructure matching.
It computes the 1024-bit fingerprint and the number of bits set in that fingerprint.
The ob.query function returns a query composite type containing the input smiles (as smiles),
the fingerprint (as fp) and the number of bits set (as fpbits).  It might be used like this.

    With query As (Select ob.query('Fc1c(F)cccc1'))
      Select id, name, cansmiles From pubchem, query
      Where ob.contains(fp, (query).fp)
      And ob.matches(cansmiles, (query).smiles);

     id  |   name   |cansmiles                                                                        
    -----+----------+---------------------------------
      57 | 10778935 | CCOC(=O)CC(=O)c1cc(F)c(c(c1F)OC)F
     262 | 10793480 | c1ccc(cc1)[Sn](c1ccccc1)c1ccccc1.OC(=O)C=Cc1c(F)c(F)c(c(c1F)F)F
     564 | 21730779 | O=C(c1ccccc1)O[Hg]c1c(F)c(F)c(c(c1[Hg]c1ccccc1)F)F
     566 | 21730788 | Fc1cc(F)c(c(c1F)[Pb](c1ccccc1)(c1ccccc1)c1ccccc1)F
     567 | 21730789 | Fc1cc(F)c(c(c1F)[Sn](c1ccccc1)(c1ccccc1)c1ccccc1)F
     568 | 21730790 | COc1c(F)c(F)c(c(c1F)F)C(=O)O[Sn](c1ccccc1)(c1ccccc1)c1ccccc1
     569 | 21730792 | CCOc1c(F)c(F)c(c(c1F)F)[Sn](c1ccccc1)(c1ccccc1)c1ccccc1

