`abemus` can be installed from github:
```R
# install required libraries (if necessary)
install.packages( "devtools" ) 
install.packages( "data.table" )
install.packages( "parallel" )

# install abemus 
library( "devtools" )
devtools::install_github("cibiobcg/abemus", build_vignettes = T)

# load 
library( "abemus" )
library( "data.table" )
library( "parallel" )
```