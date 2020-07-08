# Protein identification through SearchGUI/PeptideShaker

## Before starting identification

* Copy the .FASTA file to `.../LESAProteomics/identification/SearchGUI-3.3.20/`


### Initiate class
`this = LESAProteomics`

### Generate a parameter file
A parameter file needs to be created prior to start using SearchGUI <br/>
`this = this.createParameterFile` <br/>
<br/>
Provide a file name <br/>
`[FILENAME].par` <br/>
<br/>
Currently, the following search algorithms are supported: X!Tandem, MSGF+, and OMSSA. When X!Tandem is selected to be used, the following input is required from the user <br/>
`settings.dynamicRange` The dynamic range of the spectrum <br/> 
` settings.minFragmentMZ` The minimum _m/z_ of a fragment ion <br/> 
` settings.pyro` Adding pyrolidine as a variable modification (0: no, 1: yes) <br/> 
` settings.acetyl` Adding acetyle as a variable modification (0: no, 1: yes) <br/> 
` settings.refinement` Performing refinement after search (0: no, 1: yes) <br/> 
` settings.minPrecMZ` Minimum _m/z_ of the precursor ion <br/> 
<br/>
Alternatively, a pre-made .par file can be copied to `.../LESAProteomics/identification/SearchGUI-3.3.20/` <br/>
