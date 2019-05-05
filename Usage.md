## Computational workflow
In `step 1` and `step 2` only **control samples** are used to build the per-base error model and compute both coverage-dependent and coverage-independent allelic fraction thresholds. In `step 4` **case samples** are inspected and somatic snvs are called based on both custom filtering criteria (i.e. minimum coverage, minimum number of reads supporting an alternative allele) and allelic fraction thresholds (optimised in `step 3`). Then in `step 5`, the per-base error model computed in step 1 is exploited to further refine the final set of putative somatic snvs. Finally, output table with snvs calls can be formatted to get functional annotations by external tools (i.e. [Oncotator](https://portals.broadinstitute.org/oncotator/)).    
<br/>Since the following inputs are used in all the main steps, you can initialise them just once at the beginning of your script:  
```R
# inputs
outdir <-  "/my_project/abemus_analysis/"
sample.info.file <- "/my_project/info/sample_info_file.tsv"
targetbp <- # to be updated
pacbamfolder_bychrom <- "/my_project/data/PaCBAM_outdir_bychrom"
```
`outdir` : The main directory that will be populated with subfolders and data files generated during each step.<br/> 
`targetbp` : The folder where you created `TargetPositions_chr.RData` data as described [here]    
`sample_info_file.tsv` : The info file formatted as described [here](https://github.com/ncasiraghi/rpabemus/wiki/Input-data#sample-info-file).<br/>
`pacbamfolder_bychrom` : The path where you created per-base pileup data split by chromosome for each sample as described [here](https://github.com/ncasiraghi/rpabemus/wiki/Input-data#split-pileup-and-pabs-data-by-chromosome).

### 1. Compute the per-base error model
Control samples listed in the sample `sample.info.file` are used to compute the GSE, the coverage-based GSE and the the per-base error model.
```R
outpbem <- compute_pbem(sample.info.file = sample.info.file,
                        targetbp = targetbp,
                        outdir = outdir,
                        pacbamfolder_bychrom = pacbamfolder_bychrom)
# outs
head( outpbem$bperr )
outpbem$bperr_summary
outpbem$bperr_tabstat
```
`outpbem$bperr` : The main output is a `data.frame` reporting for each targeted position coverage information collected across the set of control samples (i.e. total coverage, number of reads supporting the reference and alternative alleles). column `bperr` indicates the sequencing error computed for each position.<br/>
`outpbem$bperr_summary` : The `summary()` information about the `bperr` distribution.<br/>
`outpbem$bperr_tabstat` : Background per-base sequencing error values. Specifically the `background_bperr` value computed as `sum(outpbem$bperr$tot_reads_supporting_alt) / sum(outpbem$bperr$tot_coverage)` and the `mean_bperr` value computed as `mean(outpbem$bperr$bperr)`.<br/>
> Outs from the `compute_pbem()` function are automatically saved as `.RData` and tab-delimited files in the default out folder `file.path(outdir,"BaseErrorModel")`.

### 2. Compute allelic fraction thresholds
```R
outafth <- compute_afthreshold(outdir = outdir,
                               pbem_dir = file.path(outdir,"BaseErrorModel"))

# outs
head( outafth$th_results )
head( outafth$th_results_bin )
head( outafth$datacount_bin )
```
### 3. Adjust coverage-dependent allelic fraction thresholds    
```R
afthcor <- adjust_af_threshold_table(controls_dir = file.path(outdir,"Controls"),
                                     pbem_dir = file.path(outdir,"BaseErrorModel"),
                                     detection.specificity = 0.995,
                                     replicas = 1000)
# outs
head( afthcor$info.tab )
head( afthcor$minaf_cov_corrected )
```
### 4. Call somatic snvs in case samples
```R
calls <- callsnvs(sample.info.file = sample.info.file,
                  PBEsim = PBEsim_data, # check how to include data in the r package
                  minaf_cov_corrected = afthcor$minaf_cov_corrected,
                  outdir = outdir,
                  outdir.calls.name = "Results",
                  targetbp = targetbp,
                  pacbamfolder_bychrom = pacbamfolder_bychrom)

head( calls$tabsnvs_index )
```
### 5. Filter somatic snvs using the per-base error model
```R
calls$tabsnvs_index_scalfact <- apply_scaling_factor(tabindex = calls$tabsnvs_index,
                                                     R = 0.5 )

head( calls$tabsnvs_index_scalfact )
```
### 6. Format outputs to get functional annotations 