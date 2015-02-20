What is a unique chemical structure?  What is a unique name?  These are important questions to consider when building a chemical database.  There are several concepts to consider to answer these questions.

### Valence Bond Theory
Molecular structures are often represented using a simple form of [valence-bond theory](http://en.wikipedia.org/wiki/Valence_bond_theory),
or [Lewis structures](http://en.wikipedia.org/wiki/Lewis_structure)
where atoms are characterized by their atomic number or symbol, and their integer formal charge.
Bonds are limited to single, double, triple, or rarely higher orders.
Additionally, aromaticity of atoms and or bonds is used to explain resonance forms of some structures.

### SMILES
[SMILES](http://daylight.com/smiles/index.html) stands for Simplified Molecular Input Line Entry System.
It is a text representation using atomic symbols to represent atoms;  -,= and # to represent single, double and triple bonds; parentheses to represent branches; and numbered tags to represent ring closures.  For example, butane is C-C-C-C or CCCC (single bonds may be omitted).  Cyclopentene can be written as C1C=CCC1.

SMILES is the preferred structure representation in openChord.  Most functions expect
the structure to be provided in that format, e.g. ob.matches, ob.avg_mw and ob.fp.
However, structures can be inter-converted to and from any of the various
 [formats supported by openBabel](http://openbabel.org/docs/dev/FileFormats/Overview.html) 
using the ob.textformat_to_textformat function, or ob.anyformat_to_anyformat for binary formats.

### Canonical SMILES
A single chemical structure may be spelled in various ways using SMILES.  For example, acetone could be
O=C(C)C or C(=O)(C)C or CC(=O)C
 or even other spellings.  Canonical SMILES provides a defined order
for the atoms from which a standard SMILES can be constructed.  This provides a unique name for
a chemical structure.  However, since the algorithm defining the order varies from openBabel to rkdit to Daylight to OpenEye to many other cheminformatics libraries, there is no practical universal canonical SMILES.  Nevertheless, if one decides on one library and sticks to that, using canonical SMILES can be very helpful.  So, for example

    select ob.cansmiles('O=C(C)C'), ob.cansmiles('C(=O)(C)C'), ob.cansmiles('CC(=O)C');
     cansmiles | cansmiles | cansmiles 
    -----------+-----------+-----------
     CC(=O)C   | CC(=O)C   | CC(=O)C

One use for canonical SMILES is to ensure that all entries for, say acetone, in your database can be
easily related to each other.  The canonical SMILES can be safely used as a unique name for a chemical structure across all tables and schemas.  The canonical SMILES columns can be indexed for
fast direct lookup and fast table joins.

### Isomers

Isomers are distinct chemical structures, each with it's own chemical properties and canonical SMILES.
For example, n-butane and isobutane.

    select ob.cansmiles('CCCC'), ob.cansmiles('C(C)(C)C');
     cansmiles | cansmiles 
    -----------+-----------
     CCCC      | CC(C)C

