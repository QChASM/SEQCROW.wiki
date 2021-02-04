# Bond Editor
## Synopsis
This tool can be used to add or erase covalent bonds, transition state (TS) bonds, H-bonds, and metal coordination bonds. For each of these, you can choose the color and radius of the bond. For H-bonds and coordination bonds, you can choose the number of dashes, and for TS bonds, you can set the transparency. 

<img src="https://raw.githubusercontent.com/QChASM/SEQCROW/images_for_wiki/tools/bondEditor.png">

## Usage
To create a covalent bond, select a pair of atoms and press the "draw bond between selected atoms" on the "covalent bonds" tab. The appearance of the new bonds is controlled by the half-bond, color, and radius options. When half-bond is checked, each half of the bond will be the same color as the bonded atoms. When half-bond is unchecked, the color picker controls the bond color. To erase a covalent bond, select the bond or a pair of bonded atoms and press "erase selected bond". 

To draw a TS bond, select a pair of atoms or at least one covalent bond. Then press the "draw TS bonds on selected atoms/bonds" button on the "TS bonds" tab. Conversely, a TS bond can be erased by selecting it and clicking the "erase selected TS bonds" button. 

## See Also
* ChimeraX's <a href="https://www.cgl.ucsf.edu/chimerax/docs/user/tools/hbonds.html">ChimeraX H-bonds tool</a>.
* ChimeraX's <a href="https://www.cgl.ucsf.edu/chimerax/docs/user/commands/bond.html">`bond`</a> command
* SEQCROW's <a href="https://github.com/QChASM/SEQCROW/wiki/Commands#tsbond">`tsbond`</a> command
* ChimeraX's <a href="https://www.cgl.ucsf.edu/chimerax/docs/user/commands/hbonds.html">`hbonds`</a> command
* ChimeraX's <a href="https://www.cgl.ucsf.edu/chimerax/docs/user/commands/delete.html">`delete`</a> command