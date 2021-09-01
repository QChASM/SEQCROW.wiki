The Orbital Tool will show molecular orbitals from files where the data is parsed. This includes FCHK files, NBO output files, and ORCA output files with 
<pre>
! PrintBasis
%scf
    print[p_mos] 1
end
</pre>

The electron density can also be calculated (assumes the molecule is in the ground state). Densities cannot currently be calculated for NBO files as the number of electrons is not parsed from the files.

Orbital-weighted Fukui donor, acceptor, and dual functions can be visualized as well, with the same stipulations as electron density.