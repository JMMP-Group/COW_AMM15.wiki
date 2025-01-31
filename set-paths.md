Before running the script you need to amend some of the paths in the section:
```
#################################################################################################
# set paths - user can amend
#################################################################################################
export CONFIG=COW_360cal
export WORK=/<directory>/<you>/<want>/<to>/<compile>/<in>
export REPO_DIR=$(pwd)/.. #COW_AMM15 repository directory
export WORK_DIR=$WORK/$CONFIG
export XIOS_DIR=$WORK/$CONFIG
export HPC_TARG=archer2-gnu-r8-d8
export NEMO_SRC=$REPO_DIR/AMM15/MY_SRCs/MY_SRC_360cal/
```

The only directory you need to set is the ```WORK``` directory, which should point to the location where the ```CONFIG``` directory will be created. The model will then be compiled inside the ```CONFIG``` directory. If you want, you can change the name of the ```CONFIG``` directory. The ```WORK_DIR``` where everything is compile is the combined path from these two. 

Note: If you want to run a second compilation while keeping your original configuration, you can simply change the ```CONFIG``` directory and run the script again. The model will be recompiled in the new directory. However, be mindful that repeatedly doing this can lead to multiple copies of files, consuming significant storage space. 

The ```XIOS_DIR``` is the same as the ```WORK_DIR``` at this stage; it will be re-exported later in the script after we compile the xios. I will change that now, as it's extremely annoying ... BRB

