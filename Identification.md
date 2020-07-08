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

### Run SearchGUI
In order to run SearchGUI, execute the following command <br/>
`this = this.runSearch` <br/>
<br/>
The user will be prompted by the message the select the search algorithms </br>
* X!Tandem: 1
* MSGF: 2
* OMSSA: 3
</br>
Thermo .RAW files will automatically converted to .MGF using ProteoWizard. Wait till search has completed <br/> <br/>

### Run PeptideShaker
To combine the search results using PeptideShaker, execute the following command <br/>
`this = this.PeptideShaker` <br/>

### Generate Extended PSM report
The report file is important for further use in spectral library generation, annotation and quantification. To generate the report, execute the following command <br/>
`this = this.generateReport` <br/>

# Protein identification using a spectral library
If not created, first follow the steps for generating a [spectral library](https://github.com/jorismeurs/LESA_Proteomics/wiki/Libraries) <br/> <br/>

Run `this = this.libraryID` to perform identification via a spectral library. The identification data is stored in `this.output.libraryID`.