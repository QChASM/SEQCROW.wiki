The Orbital Tool will show molecular orbitals from files where the data is parsed. This includes FCHK files, NBO output files, and ORCA output files with 
<pre>
! PrintBasis
%scf
    print[p_mos] 1
end
</pre>

The electron density can also be calculated (assumes the molecule is in the ground state). Densities cannot currently be calculated for NBO files as the number of electrons is not parsed from the files.

Orbital-weighted Fukui donor, acceptor, and dual functions<sup><a href="#Citations">1</a></sup> can be visualized as well, with the same stipulations as electron density.


# Citations
1. <a href="https://doi.org/10.1021/acs.jpca.9b07516"><i>J. Phys. Chem. A</i> 2019, 123, 49, 10556–10562</a>