# MS<sup>1</sup> annotation

For MS<sup>1</sup>, the tolerance window `this.settings.MS1Tolerance` is by default 10 ppm. Note that every input will be handled as ppm. <br/> <br/>

A peptide can be selected by running `this = this.selectMS1`. The corresponding information will be used to retrieve the spectrum. The .RAW file is first converted to .mzXML and the most intense scan (highest total ion current) is used for annotation.
<br/> <br/>
To annotate the spectrum, run `this = this.annotateMS1`. The user will have to provide labels to replace the Uniprot IDs during the run. A spectrum will be shown as output and saved in `.../LESAProteomics/images/` under the file name corresponding to the .MGF file. 
<br/> <br/>
The user has to option to adjust to axis limits through `this.settings.XLim` and `this.settings.YLim` for respectively the x- and y-axis. The input should be a 1 x 2 vector.

# MS<sup>2</sup> annotation

## Annotation from search results
To annotate a MS<sup>2</sup> spectrum from search results, run `this = this.annotateMS2`. The user will have to select a peptide of interest. The output will be an annotated spectrum showing the _b_- and _y_-ion series with neutral losses (-H<sub>2</sub>O; -NH<sub>3</sub>). Figures will be saved in `.../LESAProteomics/images` as `[PEPTIDESEQUENCE].tif`.

## Annotation from library identification
Annotation of MS<sup>2</sup> spectra can be done by running `this = this.annotateLibrary`. The spectrum which shows the highest cosine correlation will be used for annotation. The output figure will consists of a normalised sample spectrum with a mirror plot of the reference spectrum. Figures will be saved in `.../LESAProteomics/images` as `[PEPTIDESEQUENCE]_library.tif`.