## Sample info file
The sample info file include details about samples that are going to be processed by _rpabemus_.<br/> 
The format is simply 5 columns, tab-delimited, and there is no column header.
```
column 1: The patient ID.
column 2: The case sample ID.*
column 3: The full path to the case sample BAM file.*
column 4: The matched-case control sample ID
column 5: The full path to the matched-case control sample BAM file.

* This field must be unique.
```
* What if I have controls without matched-case samples ?<br/> 
_rpabemus_ uses control samples to build a global error-sequencing (GSE) distribution. Keep control samples without matched-case in the simple info file and fill the corresponding case column with a _NA_. 

* What if I have cases without matched-control samples ?<br/> 
_rpabemus_ considers only cases with matched-control sample to accurately call somatic snvs. Exclude case samples without matched-control from the sample info file or just fill the corresponding control column with a _NA_, _rpabemus_ will skip that row during the analysis.

## Pileup folders
### `pileups` 
### `snvs`

## Pileup folders split by chromosome
### `pileups/by_chromosome`
### `snvs/by_chromosome`
