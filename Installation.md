### _abemus_
`abemus` can be installed from github:
```R
# check installation of required libraries
require( "devtools" )
require( "data.table" )
require( "parallel" )

# install required libraries (if necessary)
install.packages( "devtools" ) 
install.packages( "data.table" )
install.packages( "parallel" )

# install rpabemus 
library( "devtools" )
devtools::install_github( "cibiobcg/abemus" )

# load 
library( "abemus" )
library( "data.table" )
library( "parallel" )
```
### _PaCBAM_