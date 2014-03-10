There are many ways of using obchord within PostgreSQL.  Most of them require a
bit of processing of chemical structure data to pre-compute molecule objects
and fingerprints.  This will enable all the [obchord functionality](Functions) and speed up
processing.  But first, here are some simple examples that work without any tables of structures,
once the ob.* extension functions are installed.
###Simple use of functions
Once the ob.* extension functions are installed, the following commands may help
you familiarize yourself with the functions.  
```
obchord=> With test As ( Select 'O=CCc1ccccc1C'::Text As smiles )
 Select ob.cansmiles(smiles), ob.inchi(smiles),
        ob.matches(smiles, 'C=O'),
        ob.count_matches(smiles, 'c'),
        ob.list_matches(smiles, 'cC', 0)
 from test;
   cansmiles   |                          inchi                          | matches | count_matches | list_matches  
---------------+---------------------------------------------------------+---------+---------------+---------------
 O=CCc1ccccc1C | InChI=1S/C9H10O/c1-8-4-2-3-5-9(8)6-7-10/h2-5,7H,6H2,1H3 | t       |             6 | {{3,2},{8,9}}
(1 row)
```
A complete list of [ob.* functions](Functions) is available.

###Create smiles fingerprint columns in your structure tables
A specific column is required in any table that is intended for use with obchord.  This is
simply a column of the [text](http://www.postgresql.org/docs/9.2/static/datatype-character.html) type
and will be named smiles in these examples.  It must contain a valid [SMILES](http://www.daylight.com/smiles/)
string.
Fingerprint columns use the [varbit](http://www.postgresql.org/docs/9.2/static/datatype-bit.html) data type
are will be named fp in these examples.
The ob.molfile_to_smiles functions can be used to populate smiles columns, or you may
already have SMILES strings available for your structures.
The ob.fp functions is used to populate fp columns.
For example, suppose you have a table named drugbank.sdf, containing [molfile](http://en.wikipedia.org/wiki/Chemical_table_file)
 representations and structure_id for your structures.
The following will create and populate a table of fingerprints.
```
Create Table obstructures (structure_id Integer, smiles text, fp varbit);
Insert Into obstructures (structure_id, smiles) Select id, ob.molfile_to_smiles(molblock) From drugbank.sdf;
Update obstructures Set fp=ob.fp(smiles);
```

###Super-structure searching
Once the smiles and fp columns are populated in a table, super-structure (or sub-struture) searching can be efficiently done.  The fp column is used to quickly filter out structures that cannot match.  Then the smiles column is used in the match function.  Here is an example:
```
obchord=> Select Count(*) From obstructures Where 
 ob.contains(fp, ob.fp('c1ccccc1C(=O)NC')) And
 ob.matches(smiles,     'c1ccccc1C(=O)NC');
 count 
-------
   164
(1 row)
```