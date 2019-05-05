### compute_pbem()
```R
outpbem <- compute_pbem()

outpbem$pbem_tab
outpbem$bperr_summary
outpbem$bperr_tabstat
```
### compute_afthreshold()
```R
outafth <- compute_afthreshold()

outafth$th_results
outafth$th_results_bin
outafth$datacount_bin
```
### adjust_af_threshold_table()
```R
afthcor <- adjust_af_threshold_table()

afthcor$info.tab
afthcor$minaf_cov_corrected
```
### callsnvs()
```R
calls <- callsnvs()

calls$tabsnvs_index
```
### apply_scaling_factor()
```R
calls$tabsnvs_index_scalfact <- apply_scaling_factor()
```