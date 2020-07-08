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
/
/
Peptide ion intensities are then retrieved via executing <br/>
`this this.getMS1Intensity` <br/>
The output intensities are stored in `this.output.MS1Data.peptideIntensity`
<br/>

