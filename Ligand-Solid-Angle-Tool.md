The solid angle tool can be used to calculate the <a href="https://en.wikipedia.org/wiki/Solid_angle">solid angle</a> for ligands. Using this tool is very similar to using the <a href="https://github.com/QChASM/SEQCROW/wiki/Buried-Volume-Tool">Buried Volume Tool</a> or <a href="https://github.com/QChASM/SEQCROW/wiki/Cone-Angle-Tool">Cone Angle Tool</a>. The solid angle (SA) in steradians can be converted to a solid <b>cone</b> angle (CA) in degrees/radians by the formula:

![f1].

Solid angles are computed numerically with a 5810-Lebedev grid. There are two choices for radii to use.
 
van der Waals radii options:
* "UMN" radii
   * <a href="https://doi.org/10.1021/jp8111556">main group</a>
   * <a href="https://doi.org/10.1023/A:1011625728803">transition metals (crystal radii)</a>
* "Bondi" radii
   * <a href="https://doi.org/10.1021/j100785a001">main group</a>

The solid angle can also be visualized. The projection radius option only affects the visualization of the solid angle, not the determination of the solid angle. 

<img src="https://raw.githubusercontent.com/QChASM/SEQCROW/images_for_wiki/tools/solid_angle.png">

Structure from:

Giuseppe Antinucci, Busra Dereli, Antonio Vittoria, Peter H. M. Budzelaar, Roberta Cipullo, Georgy P. Goryunov, Pavel S. Kulyabin, Dmitry V. Uborsky, Luigi Cavallo, Christian Ehm, Alexander Z. Voskoboynikov, and Vincenzo Busico
ACS Catalysis 2022 12 (12), 6934-6945
DOI: 10.1021/acscatal.2c00976 

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=CA=2cos^{-1}(1-\frac{SA}{2\pi})