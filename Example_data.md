# Example data for testing LESA_Proteomics

## File description
Bovine serum albumin dilutions (1x and 0.5x) digested for overnight at 37<sup>o</sup>C with sequencing grade trypsin. Each concentration was analyzed in triplicate. nanoESI-MS/MS analysis was performed using a TriVersa Nanomate coupled to a Q Exactive plus mass spectrometer. The analyte solution contained ACN/H<sub>2</sub>O/HCOOH 50:50:0.1 (v/v/v) <br>
|**File name** | **BSA concentration**|
|--------------|----------------------|
|Infusion_DDA_BSA_high|1x|
|Infusion_DDA_BSA_low|0.5x|

## Test settings
Parameter file: [BSA.par](https://github.com/jorismeurs/LESA_Proteomics/blob/master/example_data/BSA.par) <br>
FASTA file: [BSA_concatenated_target_decoy.fasta](https://github.com/jorismeurs/LESA_Proteomics/blob/master/example_data/BSA_concatenated_target_decoy.fasta) <br>
Indexed FASTA: [BSA_concatenated_target_decoy.fasta.cui](https://github.com/jorismeurs/LESA_Proteomics/blob/master/example_data/BSA_concatenated_target_decoy.fasta.cui) <br>

### General settings
|**Search parameter**|**Setting**|
|--------------------|-----------|
| Precursor tolerance| 10 ppm    |
| Precursor tolerance| 0.02 Da   |
| Search algorithm | X!Tandem    |
| Charge range | 2-4+ |
| Peptide length | 6-25 |
| Annotation level | 0 |
| Gene annotation | 0|

### X!Tandem settings
|**Parameter**|**Setting**|
|--------------------|-----------|
| Dynamic range | 1000 |
| Minimum fragment | _m/z_ 100 |
| Acetyl | 1 |
| Pyrolidone | 1 |
| Refinement | 0 |
| Minimum precursor _m/z_ | 400 |

## Search results
The Extended PSM report file (.txt) corresponding to the search results can be found here [A__B__1_Extended_PSM_Report.txt](https://github.com/jorismeurs/LESA_Proteomics/blob/master/example_data/A__B__1_Extended_PSM_Report.txt) <br>

## MS<sup>1</sup> annotation
From the search results, BSA peptides were annotated for the first file `Infusion_DDA_BSA_high_rep1.mgf` at MS<sup>1</sup> level. The annotation is shown below
![](https://github.com/jorismeurs/LESA_Proteomics/blob/master/wiki/Infusion_DDA_BSA_high_rep1.png)

## MS<sup>2</sup> annotation
This most intense BSA peptide was found to be QTALVELLK 2+ in this experiment. The annotation for the MS/MS spectrum is when  using `obj = obj.annotateMS2` and `Select PSM for annotation:     130`
![](https://github.com/jorismeurs/LESA_Proteomics/blob/master/wiki/QTALVELLK.png)

## MS<sup>2</sup> quantification results
Select the PSM number 16 for quantification `(16) QTALVELLK (m/z 507.8135) ` <br> <br>

The maximum intensity of the top 3 fragment ions is taken for quantification. `obj.output.MS2Data.topN` should contain the following values <br>

| Cell no. | Intensities |
|----------|-------------|
| 1 | 586101.062500000 <br> 554806.062500000 <br> 347358.906250000 |
| 2 | 344259.437500000 <br> 336172.593750000 <br> 212116.609375000|
| 3 | 314026.375000000 <br> 283578.437500000 <br> 176544.140625000|
| 4 | 142140.140625000 <br> 141502.578125000 <br> 84432.3984375000|
| 5 | 219807.843750000 <br> 213603.562500000 <br> 132353.140625000|
| 6 | 145459.500000000 <br> 143473.734375000 <br> 95143.7890625000|

Use `obj.setGroups` to define the concentration groups as follows <br><br>

`Group no. for Infusion_DDA_BSA_high_rep1.mgf:  1` <br>
`Group no. for Infusion_DDA_BSA_high_rep2.mgf:  1` <br>
`Group no. for Infusion_DDA_BSA_high_rep3.mgf:  1` <br>
`Group no. for Infusion_DDA_BSA_low_rep1.mgf:  2` <br>
`Group no. for Infusion_DDA_BSA_low_rep2.mgf:  2` <br>
`Group no. for Infusion_DDA_BSA_low_rep3.mgf:  2` <br>
`Group label for 1: High` <br>
`Group label for 2: Low` <br><br>

The results for MS<sup>2</sup> are shown belown

![](https://github.com/jorismeurs/LESA_Proteomics/blob/master/wiki/MS2_Quant.png)