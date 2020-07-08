# MS<sup>1</sup> quantification

First, convert the .RAw files of interest in ProteoWizard to .mzXML (32-bit; no compression). After, select the peptide of interest by executing <br/>
`this = this.MS1Quantification` <br/>
<br/>

The converted files can be load using <br/>
`this = this.getFiles` <br/>
<br/>

Peak picking is then performed using <br/>
`this = this.getMS1Peaks` <br/>
The most intense scan (highest total ion current) is selected for peak picking using the `mspeaks` function of the Bioinformatics Toolbox <br/>
<br/>

Peptide ion intensities are then retrieved via executing <br/>
`this this.getMS1Intensity` <br/>
The output intensities are stored in `this.output.MS1Data.peptideIntensity`. TIC data can be retrieved from `this.output.MS1Data.totIonCurrent`. Peak list can be retrieved from `this.data.peakList`.
<br/>

# MS<sup>2</sup> quantification

## Quantification from search results
To start quantification from search results, execute <br/>
`this = this.MS2QuantSearch` <br/><br/>

The user has to select a peptide interest after which the scan per file will be retrieved. The output `this.output.topN` will contain the top N most intense fragment ions. N can be changed to e.g. five through `this.settings.topNFragments = 5`. The spectra used for quantification are stored in `this.output.MS2Data.quantSpectrum`.

## Quantification from library identification
If identification has been using `this = this.libraryID` perform the following command to do MS<sup>2</sup> quantification <br/>
`this = this.MS2QuantLibrary` <br/>
<br/>
The user will be prompted to input a peptide of interest. That peptide will be searched against the available library. The spectrum with the highest cosine correlation is used for quantification. For the top N most intense fragments the intensity is retrieved (default N = 3). The user can change N, e.g. to 5  <br/>
`this.settings.topNFragments = 5` <br/>
<br/>
 