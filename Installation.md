### _rpabemus_
`rpabemus` can then be installed from github:
```R
# install required libraries
install.packages( "devtools" ) 
install.packages( "data.table" )
install.packages( "parallel" )

# install rpabemus 
library( "devtools" )
devtools::install_github( "ncasiraghi/rpabemus" )

# load 
library( "rpabemus" )
library( "data.table" )
library( "parallel" )
```
### _PaCBAM_