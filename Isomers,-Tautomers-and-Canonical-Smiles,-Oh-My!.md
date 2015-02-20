What is a unique chemical structure?  What is a unique chemical name?  These are important questions to consider when building a chemical database.  There are several concepts to consider to answer these questions when deciding how to build a chemical database.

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

### Isomers and Stereoisomers

Isomers are distinct chemical structures, each with it's own chemical properties and canonical SMILES.
For example, n-butane and isobutane.

    select ob.cansmiles('CCCC'), ob.cansmiles('C(C)(C)C');
     cansmiles | cansmiles 
    -----------+-----------
     CCCC      | CC(C)C

Stereoisomers are also distinct chemical structures, each with it's own chemical properties.
However, the canonical atom _orderings_ for both D-alanine and L-alanine are the same
and the canonical SMILES is the same, at least in the way that ob.cansmiles sees it.

    select ob.cansmiles('C[C@H](N)C(O)=O D-alanine'), ob.cansmiles('C[C@@H](N)C(O)=O L-alanine');
      cansmiles  |  cansmiles  
    -------------+-------------
     CC(C(=O)O)N | CC(C(=O)O)N


The ob.isosmiles function returns a SMILES with the atoms in canonical order, but
with the proper stereosomeric markings (the @ and @@ symobls in SMILES).

    select ob.isosmiles('C[C@H](N)C(O)=O D-alanine'), ob.isosmiles('C[C@@H](N)C(O)=O L-alanine');
        isosmiles     |    isosmiles    
    ------------------+-----------------
     C[C@@H](C(=O)O)N | C[C@H](C(=O)O)N

So, there is a bit of a semantic issue here.  The word canonical is used to mean
a canonical ordering of atoms.  We use the term canonical SMILES, or cansmiles to
mean the output from ob.cansmiles and the term isosmiles to mean the output
from ob.isosmiles.  Both functions produce SMILES with the atoms in the same
canonical ordering, but only the ob.isosmiles produces SMILES with stereoisomeric markings.
For structures that do not have stereo-centers, the
output from ob.cansmiles is the same as that from ob.isosmiles.

It is recommended that both a cansmiles and an isosmiles column be used in at least one
defining, central table in your databases.  For alanine, that would produce two rows, like this:

     id  |      cansmiles      |        isosmiles         
    -----+---------------------+--------------------------
     ALA | CC(C(=O)O)N         | C[C@@H](C(=O)O)N
     DAL | CC(C(=O)O)N         | C[C@H](C(=O)O)N
     DPN | NC(C(=O)O)Cc1ccccc1 | N[C@@H](C(=O)O)Cc1ccccc1
     PHE | NC(C(=O)O)Cc1ccccc1 | N[C@H](C(=O)O)Cc1ccccc1
     DPR | OC(=O)C1CCCN1       | OC(=O)[C@H]1CCCN1
     PRO | OC(=O)C1CCCN1       | OC(=O)[C@@H]1CCC

### Tautomers

[Tautomers](http://en.wikipedia.org/wiki/Tautomer) are chemical structures that differ only in the way the electrons (bonds) and hydrogen atoms are arranged on a common structural core.  They are sometimes distinguishable from each other (with differing chemical properties) and sometimes not, depending on, say temperature or other physical conditions.  Some common tautomers are keto-enol and lactam-lactim forms of a chemical structure.

For ethyl acetoacetate, the predominant form is the keto CCOC(=O)CC(C)=O,
but the enol form is also possible CCOC(=O)C=C(C)O.

![](https://github.com/tjod/obchord/blob/master/images/keto-enol.png)

> An intermediate situation is represented by ethyl acetoacetate, which at room temperature contains about 92.4 percent keto and 7.6 percent enol; at −78 °C (−108 °F), the interconversion of the two forms is slow enough for the individual substances to be isolated. The enol form is stabilized by hydrogen bonding between the hydrogen of the −OH (hydroxyl) group and the oxygen of the C=O (carbonyl) group.
<br>
[Encyclopaedia Brittanica](http://www.britannica.com/EBchecked/topic/584438/tautomerism)

These two forms have distinct cansmiles (and isomsmiles of course) but identical graphs, where
graph is defined as the connectivity of atoms (nodes) without regard to bonds (edges).  If
we also keep track of the total number of hydrogen atoms and total charge, the graph of
tautomers is the same.  While this approach is not intended to enumerate possible tautomers
of a structure, it does allow us to identify structure that are tautomers of each other.

    select ob.cansmiles('CCOC(=O)CC(C)=O'), ob.cansmiles('CCOC(=O)C=C(C)O'),
               ob.graph('CCOC(=O)CC(C)=O'),     ob.graph('CCOC(=O)C=C(C)O');
        cansmiles    |    cansmiles    |        graph        |        graph        
    -----------------+-----------------+---------------------+---------------------
     CCOC(=O)CC(=O)C | CCOC(=O)C=C(O)C | CCOC(CC(O)C)O.H10+0 | CCOC(CC(O)C)O.H10+0

Depending on the needs and scope of your database,
you may have specific information about differing tautomers, yet
still need to identify that two compounds are tautomers of each other.  It is also possible that
structures from one source are reported, possibly erroneously, as one tautomeric form, yet the same
structure is reported by another source as another tautomeric form.  You will surely want to
know that these two structures are representing the same compound.

So, it is wise to also include a graph column in at least one
defining, central table in your databases.

This is an example from a [Drugbank](http://www.drugbank.ca/downloads#structures) database showing 6 stereoisomers that are all tautomers of each other.

    Select property.tvalue As name,isosmiles From drugbank.structure Join drugbank.property
     Using (id) Where graph='OC1CCC2(C(C1)CCC1C2CCC2(C1CCC2O)C)C.H28+0'
     And property.name = 'DRUGBANK_GENERIC_NAME' Order By cansmiles;

              name               |                                isosmiles                                
    -----------------------------------+-------------------------------------------------------------------------
     Testosterone                      | O=C1CC[C@@]2(C)C(=C1)CC[C@H]1[C@@H]3CC[C@H](O)[C@@]3(C)CC[C@H]21
     testosterone patch                | O=C1CC[C@@]2(C)C(=C1)CC[C@H]1[C@H]3CC[C@@H](O)[C@@]3(C)CC[C@@H]21
     Delta1-dihydrotestosterone        | O=C1C=C[C@@]2(C)[C@@H](CC[C@@H]3[C@@H]2CC[C@]2(C)[C@@H](O)CC[C@@H]32)C1
     Androstanedione                   | O=C1CC[C@@]2(C)[C@@H](CC[C@@H]3[C@@H]2CC[C@]2(C)C(=O)CC[C@@H]32)C1
     5alpha-Androstan-3,17-Dione       | O=C1CCC2(C)C(CCC3C2CCC2(C)C(=O)CCC32)C1
     3-Beta-Hydroxy-5-Androsten-17-One | OC1CCC2(C)C(=CCC3C2CCC2(C)C(=O)CCC32)C1

![](https://github.com/tjod/obchord/blob/master/images/tautomers.png)
