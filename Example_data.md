# Example data for testing LESA_Proteomics

## File description
Equine heart myoglobin dilutions (62.5 &mu;g/mL - 1000 &mu;g/mL) _in situ_ digested for 24 hours at room temperature with sequencing grade trypsin. Each concentration was analyzed in duplicate. LESA-MS/MS analysis was performed using a TriVersa Nanomate coupled to a Q Exactive plus mass spectrometer. The extraction solvent used was ACN/H<sub>2</sub>O/HCOOH 50:50:0.1 (v/v/v) <br>
|**File name** | **Myoglobin concentration (&mu;g/mL)**|
|--------------|------------------------------------|
|Myo_63ugmL|62.5|
|Myo_125ugmL|125|
|Myo_250ugmL|250|
|Myo_500ugmL|500|
|Myo_1000ugmL|1000|

## Test settings
FASTA file: [MYG_HORSE.fasta](https://github.com/jorismeurs/LESA_Proteomics/blob/master/example_data/MYG_HORSE.fasta)

### General settings
|**Search parameter**|**Setting**|
|--------------------|-----------|
| Precursor tolerance| 10 ppm    |
| Precursor tolerance| 0.02 Da   |
| Search algorithm | X!Tandem    |
| Charge range | 2-4+ |
| Peptide length | 6-25 |
| Annotation level | 0 |
| Gene mapping | 0|

### X!Tandem settings
|**Parameter**|**Setting**|
|--------------------|-----------|
| Dynamic range | 1000 |
| Minimum fragment | _m/z_ 100 |
| Acetyl | 0 |
| Pyrolidone | 0 |
| Refinement | 0 |
| Minimum precursor _m/z_ | 400 |

## MS<sup>1</sup> results

## MS<sup>2</sup> results