# LESAProteomics
Processing LESA-MS/MS data for protein identification and quantification

![](https://github.com/jorismeurs/LESA_Proteomics/blob/master/wiki/LESAProteomics.png)

## Menu
1. [Introduction](https://github.com/jorismeurs/LESA_Proteomics/wiki/Introduction)
2. [Protein identification](https://github.com/jorismeurs/LESA_Proteomics/wiki/Identification)
3. [Spectal libraries](https://github.com/jorismeurs/LESA_Proteomics/wiki/Libraries)
4. [Spectral annotation](https://github.com/jorismeurs/LESA_Proteomics/wiki/Annotation)
5. [Protein quantification](https://github.com/jorismeurs/LESA_Proteomics/wiki/Quantification)
6. [Example data](https://github.com/jorismeurs/LESA_Proteomics/wiki/Quantification)

## Prerequisites

### Install ProteoWizard
* Download [ProteoWizard](http://proteowizard.sourceforge.net/)
* Install in the following folder `C:\ProteoWizard`

### Download SearchGUI and PeptideShaker
* Download [SearchGUI](http://compomics.github.io/projects/searchgui)
* Extract the files to the following folder `.../LESA_Proteomics/LESAProteomics/identification`
* Set `obj.settings.SearchGUIVersion` in the `LESAProteomics` class to the current SearchGUI version
* Download [PeptideShaker](http://compomics.github.io/projects/peptide-shaker)
* Extract the files to the following folder `.../LESA_Proteomics/LESAProteomics/identification`
* Set `obj.settings.PeptideShakerVersion` in the `LESAProteomics` class to the current PeptideShaker version