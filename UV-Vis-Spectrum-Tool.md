The UV/Vis Spectrum Tool can produce Boltzmann-weighted spectra for ground state excitations. These excitations can be computed using methods such as TD-DFT, EOM-CC, or ADC. 

On the first tab (components), you choose what molecules and conformers comprise the sample you are simulating. The ratio of different molecules is determined using the "ratio" option. Conformers in a molecule group are Boltzmann-weighted using the energy specified at the bottom of the tab (free, enthalpy, etc.). A separate file can be used to supply the electronic energy for the Boltzmann weighting. 

The second tab (plot) shows the spectrum, and also allows you to choose which type of spectrum to look at (UV/vis or ECD - availability depends on what is parsed from the files). Items that specify "dipole velocity" are indicating that the dipole velocity formulation was used to compute the intensities. 

Settings to change the appearance of the simulated spectrum are on the third tab (plot settings). This lets you choose the peak broadening and width, shift the excitation energies, or use eV as the units on the x-axis.

Data from a CSV file can be added to the plot from the "plot experimental data" tab.

The last tab allows you to plot specific sections of the x-axis. You can add any number of sections, defined by a minimum and maximum wavelength or excitation energy in eV.