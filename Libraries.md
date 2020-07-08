# Generate a spectral library

## Run search on library .RAW files
First, perform an identification search with SearchGUI via `this = this.runSearch`, followed by running PeptideShaker `this = this.PeptideShaker` and generate a report through `this = this.generateReport`. <br/> <br/>

## Convert search results to library file
The report will then be used to generate a library file. Execute `this = this.generateLibrary` to initiate the process. Scans listed in the PSM reports will be extracted from the .MGF files and stored as `library.mat`. The library file will be available until overwritten.