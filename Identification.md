# Protein identification through SearchGUI/PeptideShaker

## Before starting identification

* Copy the .FASTA file to .../LESAProteomics/identification/SearchGUI-3.3.20/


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
`settings.dynamicRange` <br/> The dynamic range of the spectrum
` settings.minFragmentMZ` <br/> The minimum _m/z_ of a fragment ion
` settings.pyro` <br/> Adding pyrolidine as a variable modification (0: no, 1: yes)
` settings.acetyl` <br/> Adding acetyle as a variable modification (0: no, 1: yes)
` settings.refinement` <br/> Performing refinement after search (0: no, 1: yes)
` settings.minPrecMZ` <br/> Minimum _m/z_ of the precursor ion
<br/>
Alternatively, a pre-made .par file can be copied to .../LESAProteomics/identification/SearchGUI-3.3.20/ <br/>
