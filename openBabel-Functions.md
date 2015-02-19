These are the functions that comprise the obchord extension to PostgreSQL.  They
typically reside in the ob schema and are called as in this example:
```
Select ob.smiles_to_molfile('BrCOCc1ccc(F)cc1');
```

      Function            | Returns                 | Input Arguments                                    | Description
--------------------------|-------------------------|----------------------------------------------------|------------------------------------
 anyformat_to_anyformat   | bytea                   | infil bytea, infmt text, outfmt text               | return file converted from input file.  CAUTION: using incorrect format type for input text can crash server!
 anyformat_to_anyformat   | bytea                   | infil bytea, infmt text, outfmt text, outopt text  | return file converted from input file.  CAUTION: using incorrect format type for input text can crash server!
atoms|SETOF atom| mol text, fmt text| return columns of attributes (name, x, y, z, etc.) for every atom in an input molecule
 avg_mw                   | double precision        | smi text                                           | return average molecular weight of input smiles
 cansmiles                | text                    | smi text                                           | return canonical smiles of input smiles
 contains                 | boolean                 | bit, bit                                           | return true if first bit string contain all the bits of second
 count_matches            | integer                 | smi text, sma text                                 | return number of times input smiles in arg#1 matches input smarts in arg#2
 exact_mass               | double precision        | smi text                                           | return exact mass of input smiles
 fp                       | bit                     | smi text                                           | return default 1024-bit fingerprint of input smiles
 fp                       | bit                     | smi text, nbits integer                            | return nbits-sized fingerprint of input smiles
 graph                    | text                    | smi text                                           | return graph of input smiles, i.e. atom symbols and connectivity with all bond orders set to one, followed by H atom count.  useful for comparing tautomers
 hb_acceptors             | integer                 | smi text                                           | return number of hydrogen bond acceptors of input smiles
 hb_donors                | integer                 | smi text                                           | return number of hydrogen bond donors of input smiles
 impsmiles                | text                    | smi text                                           | return implicit-H smiles of input smiles
 inchi                    | text                    | smi text                                           | return InChi representation of input smiles
 inchikey                 | text                    | smi text                                           | return InChi key representation of input smiles
 input_extensions         | SETOF text              |                                                    | return valid input format extensions
 input_formats            | SETOF text              |                                                    | return valid input format extensions and descriptions
 isosmiles                | text                    | smi text                                           | return canoncal isomeric smiles of input smiles
 keksmiles                | text                    | smi text                                           | return kekule smiles of input smiles.  Currently not working
 list_map| integer[]          | amol text, afmt text, bmol text, bfmt text, istart integer| return array of atoms of input mol in arg#1 having format arg#2 mapping to input file in arg#3 having format arg#4. arg#5 indicates index of first atom, typically 1 or 0
 list_maps| SETOF integer[]| amol text, afmt text, bmol text, bfmt text, istart integer| return set of arrays of atoms of input mol in arg#1 having format arg#2 mapping to input file in arg#3 having format arg#4. arg#5 indicates index of first atom, typically 1 or 0
 list_match               | integer[]               | smi text, sma text, imatch integer, istart integer | return array(s) of atoms of input smiles in arg#1 matching input smarts in arg#2. arg#3 indicates which match. arg#4 indicates index of first atom, typically 1 or 0
 list_matches             | integer[]               | smi text, sma text, imatch integer, istart integer | return array(s) of atoms of input smiles in arg#1 matching input smarts in arg#2. arg#3 indicates which match. arg#4 indicates index of first atom, typically 1 or 0
 list_matches             | integer[]               | text, text                                         | return array of atoms of input smiles in arg#1 in first match of input smarts in arg#2. same as list_matches($1, $2, 1, 0)
 list_matches             | integer[]               | text, text, integer                                | return array(s) of atoms of input smiles in arg#1 matching input smarts in arg#2. arg#3 indicates which match. same as list_matches($1, $2, $3, 0)
 logp                     | double precision        | smi text                                           | return octanol/water partition coefficient of input smiles
 map_set| SETOF atom_map| amol text, afmt text, bmol text, bfmt text, istart integer| return rows of atom pairs of input mol in arg#1 having format arg#2 mapping to input file in arg#3 having format arg#4. arg#5 indicates index of first atom, typically 1 or 0
 matches                  | boolean                 | smi text, sma text                                 | return true if input smiles in arg#1 matches input smarts in arg#2
 molfile_properties       | SETOF ob.named_property | molfil text                                        | return all named_property data type from input molfile containing name/value pairs
 molfile_property         | SETOF text              | molfil text, fname text                            | return all values of named property from input molfile containing name/value pairs
 molfile_property         | text                    | molfil text, fname text, itag integer              | return one value of named property from input molfile containing name/value pairs
 molfile_to_smiles        | text                    | molfil text                                        | return smiles from input molfile
 obmol_to_smiles          | text                    | obmol bytea                                        | experimental
 output_extensions        | SETOF text              |                                                    | return valid output format extensions
 output_formats           | SETOF text              |                                                    | return valid output format extensions and descriptions
 release                  | text                    |                                                    | return release version
 rot_bonds                | integer                 | smi text                                           | return number or rotatable bonds of input smiles
 smarts                   | SETOF text              | sma text                                           | return table of smarts in buffer
 smiles                   | SETOF text              | smi text                                           | return table of smiles in buffer
 smiles_to_bond_set       | SETOF integer[]         | smi text                                           | return set of bonds (atom,atom,bond order) of input smiles
 smiles_to_bonds          | integer[]               | smi text                                           | return array of bonds (atom,atom,bond order) of input smiles
 smiles_to_molfile        | text                    | smi text                                           | return molfile converted from input smiles
 smiles_to_obmol          | bytea                   | smi text                                           | experimental
 smiles_to_symbols        | text[]                  | smi text                                           | return array of atomic symbols of input smiles
 substructure             | text                    | smi text, atomlists integer[]                      | return smiles or smarts containing only atoms in input list
 substructure1            | text                    | smi text, atoms integer[]                          |
 textformat_to_textformat | text                    | infil text, infmt text, outfmt text                | return mol in outfmt format converted from input mol in infmt format
 textformat_to_textformat | text                    | infil text, infmt text, outfmt text, outopt text   | return mol in outfmt format converted from input mol in infmt format, using option output
 tpsa                     | double precision        | smi text                                           | return topological polar surface area of input smiles
 valid                    | boolean                 | smi text                                           | return true if input smiles is valid
