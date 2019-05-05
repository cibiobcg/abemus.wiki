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
Control samples listed in the sample `sample.info.file` are used to compute the GSE, the coverage-based GSE and the per-base error model.
```R
outpbem <- compute_pbem(sample.info.file = sample.info.file,
                        af_max_to_compute_pbem = 0.2,
                        coverage_min_to_compute_pbem = 10,
                        coverage_binning = 50,
                        af_max_to_compute_thresholds = 0.2,
                        coverage_min_to_compute_thresholds = 10,
                        targetbp = targetbp,
                        outdir = outdir,
                        pacbamfolder_bychrom = pacbamfolder_bychrom)
# outs
head( outpbem$bperr )
outpbem$bperr_summary
outpbem$bperr_tabstat

# info and params
?compute_pbem()
```
By using this setting (default), the per-base error model will be computed using only positions with an allelic fraction < 0.2 (`af_max_to_compute_pbem`) and at coverage > 10 (`coverage_min_to_compute_pbem`). Similarly, the GSE distribution will be built using only positions with an allelic fraction < 0.2 (`af_max_to_compute_thresholds`) and coverage > 10 (`coverage_min_to_compute_thresholds`). Coverage-dependent GSE distributions are computed by grouping together positions accordingly with the `coverage_binning` parameter.    

`outpbem$bperr` : The main output is a `data.frame` reporting for each targeted position coverage information collected across the set of control samples (i.e. total coverage, number of reads supporting the reference and alternative alleles). column `bperr` indicates the sequencing error computed for each position.<br/>
`outpbem$bperr_summary` : The `summary()` of the per-base sequencing error distribution.<br/>
`outpbem$bperr_tabstat` : The background per-base sequencing error values.<br/>
Data for GSE distributions are saved in files `afgtz.tsv` and `afz.RData` and stored in the default out folder `file.path( outdir, "BaseErrorModel" )`.<br/>
> All outs from the `compute_pbem()` function are automatically saved as `.RData` and tab-delimited files in the default out folder `file.path( outdir, "BaseErrorModel" )`. You can indicate the name of a different out folder using the parameter `outdir.bperr.name`, so that your outputs will be in `file.path( outdir, outdir.bperr.name )`.

### 2. Compute allelic fraction thresholds
Data created in `step 1` are used here to compute allelic fractions thresholds. The `compute_afthreshold()` function will look for `afgtz.tsv` and `afz.RData` data in the `pbem_dir` (as for `step 1` the default directory is file.path(outdir,"BaseErrorModel"), indicate a different path if you want to use a different folder).
```R
outafth <- compute_afthreshold(outdir = outdir,
                               pbem_dir = file.path(outdir,"BaseErrorModel"),
                               coverage_binning = 50) # must be the same used in compute_pbem()

# outs
head( outafth$th_results )
head( outafth$th_results_bin )

# info and params
?compute_afthreshold()
```
`outafth$th_results` : The array of coverage-independent allelic fraction thresholds. Each value of the array is an allelic fraction threshold computed using a range of detection specifities (`names( outafth$th_results )`).    
`outafth$th_results_bin` : The matrix of detection.specifity x bins_of_coverage. Each value is the coverage-dependent allelic fraction threshold to use given the coverage of a position and a desired `detection.specificity`.<br/>  
> All outs from the `compute_afthreshold()` function are automatically saved as `datathreshold.RData` file in the default out folder `file.path( outdir, "Controls" )`. You can indicate the name of a different out folder using the parameter `outdir.afth.name`, so that your outputs will be in `file.path( outdir, outdir.afth.name )`.

### 3. Adjust coverage-dependent allelic fraction thresholds
In this step, allelic fraction thresholds estimated using problematic sparse coverage-dependent GSE distributions are tested and corrected. The `adjust_af_threshold_table()` function will look for `afgtz.tsv` and `afz.RData` data in the `pbem_dir` (default directory is `file.path(outdir,"BaseErrorModel")`) and `datathreshold.RData` file in the `controls_dir` (default directory is `file.path(outdir,"Controls")`).        
```R
afthcor <- adjust_af_threshold_table(controls_dir = file.path(outdir,"Controls"),
                                     pbem_dir = file.path(outdir,"BaseErrorModel"),
                                     detection.specificity = 0.995,
                                     replicas = 1000)
# outs
head( afthcor$minaf_cov_corrected )

# info and params
?adjust_af_threshold_table()
```
`afthcor$minaf_cov_corrected` : The array of corrected coverage-based allelic fraction thresholds for the `detection.specificity ` indicated.

> All outs from the `adjust_af_threshold_table()` function are automatically saved as `.RData` files in the indicated `controls_dir`.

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