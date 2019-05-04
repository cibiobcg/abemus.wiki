## Sample info file
The sample info file include details about samples that are going to be processed by `rpabemus`.<br/> 
The format is simply 5 columns, tab-delimited, and there is no column header.
```
column 1: The patient ID.
column 2: The case sample ID.*
column 3: The full path to the case sample BAM file.*
column 4: The matched-case control sample ID
column 5: The full path to the matched-case control sample BAM file.

* This field must be unique.
```
* What if you have controls without matched-case samples ?<br/> 
`rpabemus` uses control samples to build a global error-sequencing (GSE) distribution. Keep control samples without matched-case in the simple info file and fill the corresponding case column with a _NA_. 

* What if you have cases without matched-control samples ?<br/> 
`rpabemus` considers only cases with matched-control sample to accurately call somatic snvs. Exclude case samples without matched-control from the sample info file or just fill the corresponding control column with a _NA_, `rpabemus` will skip that row during the analysis.

Here an example of a valid sample info file:
```R
PT01   CASE_A   /my_project/data/CASE_A.bam   CTRL_A   /my_project/data/CASE_A.bam
PT01   CASE_B   /my_project/data/CASE_B.bam   CTRL_B   /my_project/data/CASE_B.bam
PT02   CASE_C   /my_project/data/CASE_C.bam   CTRL_C   /my_project/data/CASE_C.bam
PT03   NA       NA                            CTRL_D   /my_project/data/CASE_D.bam
PT04   CASE_E   /my_project/data/CASE_E.bam   NA       NA   
```
Control samples `CTRL_A`, `CTRL_B`, `CTRL_C` and `CTRL_D` will be used to build the GSE.<br/>
Case samples `CASE_A`, `CASE_B`, `CASE_C` will be investigated to check for somatic snvs.

## Targeted genomic regions

## Pileup folders
### `pileups` 
### `snvs`

## Pileup folders split by chromosome
### `pileups/by_chromosome`
### `snvs/by_chromosome`
