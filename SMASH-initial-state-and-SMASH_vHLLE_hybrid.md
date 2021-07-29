## Pre-requisites
It is assumed that all the codes are pulled from their respective repositories so that they are located in one common (parent) directory as in the picture:
![code directories layout](https://github.com/yukarpenko/vhlle_wiki_images/blob/main/Screenshot_20210729_101235.png)

## SMASH installation
* PYTHIA 8.303: download, unpack, run `./configure` `make -jN`
* download, unpack and compile Eigen
* to build SMASH: pull it from SMASH repository, cd into smash sub-directory, then run \
  `mkdir build && cd build` \
  `cmake .. -DPythia_CONFIG_EXECUTABLE=../../pythia8303/bin/pythia8-config -DCMAKE_PREFIX_PATH=../../eigen-3.3.7`

## SMASH-vHLLE-hybrid
After install:
`git checkout schaefer/update_to_python3`
...
`mkdir build && cd build`
`cmake .. -DSMASH_PATH=$HOME/codes/smash/build -DVHLLE_PATH=$HOME/codes/vhlle -DVHLLE_PARAMS_PATH=$HOME/codes/vhlle_params/ -DSAMPLER_PATH=$HOME/codes/smash-hadron-sampler/build`