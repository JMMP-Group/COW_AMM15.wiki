The beginning of the (setup_Coupled_AMM15_WW3)[https://github.com/JMMP-Group/COW_AMM15/blob/main/scripts/setup_Coupled_AMM15_WW3] introduces the script. As the Archer2 helpdesk assisted us with part of this work, some additional resources on the coupling can be found in their [nemo-ww3](https://github.com/EPCCed/ww3-nemo/tree/main) repository, which is cited in the script. 

Notes:
- the ```set -e ``` ensures that the script exits immediately if any command fails, preventing from any incorrect execution. The lines echoed in ```display_usage()``` will appear on your screen if the function is called before the script exits with an error (exit 1). However, ```display_usage()``` does not run automatically; it must be triggered somewhere in the script. Currently, it is not being used, but you can call it if you modify the script, need debugging assistance, or find it useful for handling errors. 

- the ```#!/bin/bash``` shebang specifies that the script should be run using the Bash shell.

- the ```${0##*/}``` just writes the name of the script out. 

```
#!/bin/bash
# Script to set up coupled AMM15-WW3 on  ARCHER2
# Note: architecture files and OASIS configuration files 
# can also be found in the archer2 helpdesk GIT repository:
# https://github.com/EPCCed/ww3-nemo/tree/main
set -e 
display_usage() { 
   echo
   echo "  Auto-Config: AMM15-WW3 on ARCHER2"
   echo "  ***************************************"
   echo
   echo "  usage: ${0##*/} set paths in this file "
   echo
   exit 1
	} 
```