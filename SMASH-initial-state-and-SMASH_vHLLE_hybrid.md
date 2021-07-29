## Pre-requisites
It is assumed that all the codes are pulled from their respective repositories so that they are located in one common (parent) directory as in the picture:
![code directories layout](https://github.com/yukarpenko/vhlle_wiki_images/blob/main/codes-layout.png)

## vHLLE and parameters
* Pull Anna Schafer's fork of vHLLE from [her repository](https://github.com/akschaefer/vhlle) \
Make sure the branch is `smash_hybrid`. Compile the code.
* Pull vHLLE parameters from [this repository](https://github.com/yukarpenko/vhlle_params).

## SMASH installation
* PYTHIA 8.303: download, unpack, run `./configure` `make -jN` where N is number of threads to use, e.g. `make -j8`
* download, unpack and compile Eigen
* to build SMASH: pull it from SMASH repository, cd into smash sub-directory, then run \
  `mkdir build && cd build` \
  `cmake .. -DPythia_CONFIG_EXECUTABLE=../../pythia8303/bin/pythia8-config -DCMAKE_PREFIX_PATH=../../eigen-3.3.7`

## SMASH-hadron-sampler
Pull it from the [smash-hadron-sampler repository](https://github.com/smash-transport/smash-hadron-sampler) and follow the build instructions.

## SMASH-vHLLE-hybrid
pull it from the [smash-vhlle-hybrid repository](https://github.com/smash-transport/smash-vhlle-hybrid). Then cd into `smash-vhlle-hybrid` subdir and run \
`git checkout schaefer/update_to_python3` \
`mkdir build && cd build` \
`cmake .. -DSMASH_PATH=$HOME/codes/smash/build -DVHLLE_PATH=$HOME/codes/vhlle -DVHLLE_PARAMS_PATH=$HOME/codes/vhlle_params/ -DSAMPLER_PATH=$HOME/codes/smash-hadron-sampler/build` \
After that, one should be able to run the individual stages of SMASH-vHLLE-hybrid as follows:
`make AuAu_8.8_IC` \
`make AuAu_8.8_hydro` \
`make AuAu_8.8_sampler` \
`make AuAu_8.8_afterburner`