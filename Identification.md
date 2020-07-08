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
`settings.dynamicRange` <br/>
` settings.minFragmentMZ` <br/>
` settings.pyro` <br/>
` settings.acetyl` <br/>
` settings.refinement` <br/>
` settings.minPrecMZ` <br/>
<br/>
Alternatively, a pre-made .par file can be copied to .../LESAProteomics/identification/SearchGUI-3.3.20/ <br/>
