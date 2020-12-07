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

## MS<sup>2</sup> results
![MS2 Fold Change](https://github.com/jorismeurs/LESA_Proteomics/blob/master/wiki/MS2_quant.png)