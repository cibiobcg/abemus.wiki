## Sample info file
The sample info file includes details about samples that are processed by `rpabemus`.<br/> 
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
`rpabemus` looks for snvs in genomic regions of interest. These genomic regions must be in the [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) tab-delimited format and sorted (i.e. [sortBed](https://bedtools.readthedocs.io/en/latest/content/tools/sort.html)). There is no column header.<br/>

The 3 required BED fields are:

```
column 1: Chromosome name ("chr" annotation must be consistent with the one in BAM file).
column 2: Starting position of the genomic region.
column 3: Ending position of the genomic region.
```
> The ending position is not included in the display of the feature. For example, the first 100 bases of a chromosome are defined as start_base=0, end_base=100, and span the bases numbered 0-99.

## Per-base pileup data
### Get `.pileup` and `.pabs` data with PaCBAM 
```
pacbam bed=regions_merged.bed vcf=snps.vcf fasta=hg19.fasta strandbias mode=5 out=PaCBAM_outdir
```
### Split `.pileup` and `.pabs` data by chromosome
Pileup data from PaCBAM tool are split by chromosome in order to speed up the computational workflow. This task can be achieved by the `rpabemus` built-in function `split_pacbam_bychrom()` 

**Usage** ( `?split_pacbam_bychrom` )
```R
split_pacbam_bychrom(targetbed = "/my_project/info/regions_merged.bed",
                     pacbamfolder = "/my_project/data/PaCBAM_outdir",
                     pacbamfolder_bychrom = "/my_project/data/PaCBAM_outdir_bychrom")
```
The `targetbed` is the BED tab-delimited file with [targeted genomic regions](https://github.com/ncasiraghi/rpabemus/wiki/Input-data/#targeted-genomic-regions);<br/>
The `pacbamfolder` is the folder in which original `.pileup` and `.pabs` output data from PaCBAM are saved;<br/>
Output data will be written in the indicated `pacbamfolder_bychrom` and it will contain a subfolder for each sample (both cases and controls) with `.pileup` and `.pabs` data split by chromosome:  
```
pacbamfolder_bychrom/
   SAMPLE_id/
      pileup/
         chr1.pileup
         chr3.pileup
         ...
      snvs/
         chr1.pabs
         chr3.pabs
         ...
```
> The `pacbamfolder_bychrom` out directory is not created by the `split_pacbam_bychrom()` function, make sure to create it in advance.
> Only data present in the folder `pacbamfolder_bychrom` will be considered in the downstream analysis.
