These are the openchord functions that are part of openchord and typically reside in the oc schema.
They are called as in these examples:
```
Select oc.amw('BrCOCc1ccc(F)cc1');
Select oc.public166keys('BrCOCc1ccc(F)cc1');
Select oc.similarity('BrCOCc1ccc(F)cc1', 'c1ccccc1');
```

 Functions     | Returns          | Input arguments      | Description
---------------|------------------|----------------------|---------------
 amw           | numeric          | text                 | average molecular weight of smiles
 andsum        | bit              | bit                  | aggregate function to sum(and) bits
 bit_array     | integer[]        | b bit                | array of bits that are set in input bitstring
 bit_contains  | boolean          | bit, bit             | does first bitstring have all bits of second set?
 bit_density   | real             | bit                  | useful for analysis of fingerprints
 bit_set       | bit              | bit, integer         | set Nth bit
 contains      | boolean          | bit, bit             | sql equivalent of bit_contains for fixed lengths
 euclid        | real             | bit, bit             | standard euclid similarity of fingerprints
 glogp         | numeric          | text                 | glogP using gNova fragments of input smiles
 hamming       | real             | bit, bit             | standard hamming similarity of fingerprints
 hex           | text             | bit                  | hexadecimal representation of bit string
 isbit_set     | boolean          | bit, integer         | is Nth bit set?
 nbits_set     | integer          | bit                  | number of bits set
 orsum         | bit              | bit                  | aggregate function to sum(or) bits
 public166fp   | bit              | text                 | public 166 fragment keys of input smiles
 public166keys | integer[]        | text                 | public 166 fragment keys of input smiles
 similarity    | real             | bit, bit             | standard dice similarity of fingerprints
 similarity    | real             | text, text           | standard dice similarity of smiles using public166key
 tanimoto      | real             | bit, bit             | standard tanimoto similarity of fingerprints 
 tpsa          | numeric          | text                 | polar surface area of smiles, by Ertl's method
 tversky       | real             | bit, bit, real, real | standard tversky similarity of fingerprints