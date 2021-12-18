The Process Thermochemistry tool calculate thermal corrections to electronic energy. This requires a structure with an associated energy and/or frequency information (<i>i.e</i> Gaussian, ORCA, or Psi4 output). Multiple conformers can be grouped together to calculate relative energies. Thermochemistry information can be exported by saving to a file or copying directly to the clipboard in CSV format. 

The quasi-RRHO free energy from <a href="https://doi.org/10.1002/chem.201200497">Grimme</a> and the quasi-harmonic free energy from <a href="https://doi.org/10.1021/jp205508z">Truhlar <i>et. al.</i></a> can both be used to mitigate errors in vibration frequencies. In short, quasi-RRHO uses a damping function on the entropy contribution of frequencies, and the entropy is supplemented with free rotor entropy. Modes with frequencies below ω<sub>0</sub> are dampened much more than those above. Quasi-harmonic treats all frequencies below ω<sub>0</sub> as ω<sub>0</sub>.

<img src="https://github.com/QChASM/ChimAARON/blob/images_for_wiki/tools/thermochem.png">

<img src="https://github.com/QChASM/ChimAARON/blob/images_for_wiki/tools/relativeThermochem.png">

<br>

The energy of each conformer group is calculated using the partition function of the conformer ensemble:
<br>
<img src="http://chart.apis.google.com/chart?cht=tx&chl=F^x=\sum_{i}^{conformers}e^{-\beta E_{i,j}^x}">
<br>
<img src="http://chart.apis.google.com/chart?cht=tx&chl=E_j^x=-\frac{1}{\beta}ln(F^x)">
<br>
where <img src="http://chart.apis.google.com/chart?cht=tx&chl=E_{i,j}^x"> is the energy (<i>i.e.</i> electronic energy, enthalpy, free energy, <i>etc.</i>) of the i<sup>th</sup> conformer, and <img src="http://chart.apis.google.com/chart?cht=tx&chl=E_j^x"> is the ensemble energy (<i>i.e.</i> electronic energy, <i>etc.</i>) for the j<sup>th</sup> molecule group. The energies of the reference group and the "other" group are the sum of the energies of their ensembles':
<br>
<img src="http://chart.apis.google.com/chart?cht=tx&chl=\Delta E^x = \sum_{j}^{other\ groups}E_j^x - \sum_{k}^{ref.\ groups}E_k^x">


<br>
ZPE is the RRHO enthalpy at 0 K.