I am gonna list all the errors I came across while running this code as a new user.

<br>
1. INSERT SEQUENCE needs the sequence to be extracted from the pdb file, one can extract the sequence via python/perl script or anything else that one prefers.
But when I did the same using bash commands, the resulting sequence gave me an error - Segmentation Fault.
Is there a particular format of the sequence is supposed to be?
<br>
2. The Path variables need to be changed everywhere.
<br>
<strike>
3. File ligand-charge.awk missing 
</strike> added to the git repo now
<br>
<strike>
4. INSERT LIGAND should come right after INSERT SEQUENCE and before READ PDB, the command sequence in the example-input should be followed.
</strike> sequence is important and should be followed in the input file
<br>
5. How do we decide the exponent of GO potential.
<br>
<strike>
6. How do we get two different types of Ligand-proteins for docking, the intial structure and the native form, I can get one from the RCSB protein data bank, what about the other one.
</strike>
<br>
7. The atom names for the ligand will be different in the one parameterized and the initial structure, the error I get are - Could not find atom- C1, C2... all the ligand atoms.
<br>
