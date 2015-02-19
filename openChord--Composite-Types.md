openChord uses several SQL composite types to contain multiple pieces of information - not easy using simple types, such as text and numeric.

Type|Components|Description
----|----------|-----------
atom|integer id|serial number of atom in input format
    |text name |name, if provided by input format, else atomic symbol
    |integer atomic_number|atomic number of atom