## Computational workflow
In `step 1` and `step 2` only **control samples** are used to build the per-base error model and compute both coverage-dependent and coverage-independent allelic fraction thresholds. In `step 4` **case samples** are inspected and somatic snvs are called based on both custom filtering criteria (i.e. minimum coverage, minimum number of reads supporting an alternative allele) and allelic fraction thresholds (optimised in `step 3`). Then in `step 5`, the per-base error model computed in step 1 is exploited to further refine the final set of putative somatic snvs. Finally, output table with snvs calls can be formatted to get functional annotations by external tools (i.e. [Oncotator](https://portals.broadinstitute.org/oncotator/)).    

### 1. Compute the per-base error model
```R
# inputs
outdir <-  "/my_project/abemus_analysis/"
sample.info.file <- "/my_project/info/sample_info_file.tsv"
targetbp <- # to be corrected
pacbamfolder_bychrom <- "/my_project/data/PaCBAM_outdir_bychrom"

outpbem <- compute_pbem(sample.info.file = sample.info.file,
                        targetbp = targetbp,
                        outdir = outdir,
                        pacbamfolder_bychrom = pacbamfolder_bychrom)
# outs
head( outpbem$bperr )
outpbem$bperr_summary
outpbem$bperr_tabstat
```
### 2. Compute allelic fraction thresholds

### 3. Adjust coverage-dependent allelic fraction thresholds    

### 4. Call somatic snvs in case samples

### 5. Filter somatic snvs using the per-base error model

### 6. Format `rpabemus` outputs for functional annotations 