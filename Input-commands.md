This section explains all the commands used in the input file - example-go-input.txt

1. `READ FFIELD filename` - Read a force field file (Tinker format). The force field
file should match the force field compiler directive used
to compile the program.

2. `READ DEFS filename` - Read a definitions file.

3. `INSERT SEQUENCE` - Add a protein chain to the system with a sequence on
subsequent lines. For proteins with standard termini,
the N-terminal and C-terminal amino acids must be
labeled with an extra “N” or “C” ‘in the sequence as
shown above. The word “END” terminates the list of
residues.

4. `AAREGION subset` - Define the all-atom region. subset may be none, all,
or a list of residue numbers and ranges.

5. `READ PDB filename `- Read a PDB file. 

6. `SEDDD epsilon(0) epsilon(1) c tol filename` - Set parameters for the electrostatic interaction. 

7. `WRITE PSF filename` - Write a PSF file that can be used for visualizing the
trajectory in VMD (see TRAJ command below). This
PSF file should not be used for analysis or simulation
in CHARMM or NAMD. Also, bonds will be missing
in the coarse-grained region of the protein (except for
the backbone), although atoms will still be present.
This may result in a strange appearance in VMD.

8. `WRITE PDB filename` - Write a PDB file containing the current coordinates.

9. `INSERT LIGAND residue-name` - Add a ligand with the specified residue to the system.
The ligand residue must be defined in the definitions
file.

10. `CUTOFF distance `- Set the cutoff (in Å) for van der Waals and electrostatic
interactions.

11. `BOXSIZE length` - Enable cubic periodic boundary conditions and set the
box length. I am not sure about the status of this
feature in this code.

12. `GO_HARDCORE radius` - Set the hard core radius (r HC above) in Å.

13. `GO_NATIVE distance` - Set the cutoff distance for determining native contacts
in the Go model.

14. `GO_EXPONENTS m n` - Set the exponents m and n in the Go model.

15. `GO_WELLDEPTH energy` - Set the well depth ε of the Go model.

16. `NATIVE_STATE filename` - Used to
specify the native state separately from the initial starting structure.

17. `MOVES` - Introduces section describing Monte Carlo move sizes
and mixture. Each subsequent line names a move type,
then gives the fraction of moves of that type and the
maximum size. The list is terminated by END.

18. `TEMP temperature` - Set the temperature in K.

19. `SEED seed `- Set the random number seed (an unsigned 64-bit inte-
ger). If set to zero or omitted, a random seed will be
chosen based on the time.

20. `TRAJ filename` - Set the filename for writing the trajectory (DCD file
format).

21. `SAVEFREQ int` - Set the frequency for saving frames to the the trajec-
tory.

22. `PRINTFREQ int` - Set the frequency for printing energies.

23. `DOCKPREP distance angle bond_angle` - Prepare for docking by centering the ligand on the
all-atom region and giving it a random translation,
rotation, and bond rotation.

24. `ENERGY` - Compute and output the energy and its terms.

25. `RUN steps or MC steps` - Run Monte Carlo for the designated number of trial
moves.


