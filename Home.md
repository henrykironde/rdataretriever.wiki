Welcome to the rdataretriever wiki!

Developer Note:

Make sure you don't have instances of rdataretriever installed.
```
remove.packages("rdataretriever")
library(devtools)
install.packages(".../rdataretriever", repos = NULL, type="source")
Sys.which("python")
PATH=paste(".../Environments/env-python2/bin/python", Sys.getenv("PATH"), sep=":")
Sys.which("python")
Sys.setenv(PATH=paste(".../Environments/env-python2/bin/", Sys.getenv("PATH"), sep=":"))
Sys.setenv(PYTHONPATH=paste(".../Environments/env-python2/bin/python"))
Sys.which("python")
rdataretriever::datasets()
devtools::test()
```


