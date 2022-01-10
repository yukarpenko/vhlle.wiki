## Pre-requisites
It is assumed that all the codes are pulled from their respective repositories so that they are located in one common (parent) directory as in the picture:
![code directories layout](https://github.com/yukarpenko/vhlle_wiki_images/blob/main/codes-layout.png)

## vHLLE and parameters
* ~~Pull Anna Schafer's branch of vHLLE from [the repository](https://github.com/yukarpenko/vhlle/tree/schaefer/smash_interface) \
Make sure to checkout to the branch `schaefer/smash_interface`. Compile the code with `make`.~~
* Pull vHLLE from this repository. Make sure to stay in a branch stable_ebe. Compile the code with `make`.
* Pull vHLLE parameters from [this repository](https://github.com/yukarpenko/vhlle_params).

## SMASH installation
* PYTHIA 8.303: download, unpack, run `./configure` `make -jN` where N is number of threads to use, e.g. `make -j8`
* download, unpack and compile Eigen
* to build SMASH: pull it from SMASH repository, cd into smash sub-directory, then run \
  `mkdir build && cd build` \
  `cmake .. -DPythia_CONFIG_EXECUTABLE=../../pythia8303/bin/pythia8-config -DCMAKE_PREFIX_PATH=../../eigen-3.3.7`

## SMASH-hadron-sampler
* Pull it from the [smash-hadron-sampler repository](https://github.com/smash-transport/smash-hadron-sampler)
* to build smash-hadron-sampler run: \
  `export SMASH_DIR=[...]/smash` \
  `cd smash-hadron-sampler` \
  `cp -r ../smash/cmake ./` \
  `mkdir build && cd build` \
  `cmake .. -DCMAKE_INSTALL_PREFIX=../../eigen-3.3.7/ -DPythia_CONFIG_EXECUTABLE=../../pythia8303/bin/pythia8-config` \
  `make`

## SMASH-vHLLE-hybrid
!! The instruction below works when the default python interpreter is python3. \
Pull the hybrid from [smash-vhlle-hybrid repository](https://github.com/smash-transport/smash-vhlle-hybrid). Then cd into `smash-vhlle-hybrid` subdir and run \
`git checkout schaefer/update_to_python3` \
`mkdir build && cd build` \
`cmake .. -DSMASH_PATH=$HOME/codes/smash/build -DVHLLE_PATH=$HOME/codes/vhlle -DVHLLE_PARAMS_PATH=$HOME/codes/vhlle_params/ -DSAMPLER_PATH=$HOME/codes/smash-hadron-sampler/build` \
After that, one should be able to run the individual stages of SMASH-vHLLE-hybrid as follows:
`make AuAu_8.8_IC` \
`make AuAu_8.8_hydro` \
`make AuAu_8.8_sampler` \
`make AuAu_8.8_afterburner` \
The default configuration file for vHLLE sets up a rather large hydrodynamic grid which may exceed available RAM on some machines -> vHLLE execution will be aborted. To circumvent that, reduce the `nz` parameter from 201 to 101 in: \
`codes/smash-vhlle-hybrid/configs/vhlle_hydro`

## Running SMASH-vHLLE-hybrid **not** using CMake
It is possible to execute the individual stages of the hybrid directly (not using GNU make), by running the following commands: \
__SMASH IS:__
`./smash -o $HOME/codes/smash-vhlle-hybrid/build/Hybrid_Results/AuAu_8.8/1/IC -i /home/yura/codes/smash-vhlle-hybrid/configs/smash_initial_conditions_AuAu.yaml -c Modi:\ {Collider:\ {Sqrtsnn:\ 8.8}} -f`

__Hydro:__
`./hlle_visc $HOME/codes/smash-vhlle-hybrid/build/Hybrid_Results/AuAu_8.8/1/Hydro/vhlle_config`

__Hadron sampling:__
`./sampler events 1 $HOME/codes/smash-vhlle-hybrid/build/Hybrid_Results/AuAu_8.8/1/Sampler/sampler_config`

__Final-state hadronic cascade (SMASH):__
`./smash -i $HOME/codes/smash-vhlle-hybrid/configs/smash_afterburner.yaml -c Modi:\ {\ List:\ {\ File_Directory:\ $HOME/codes/smash-vhlle-hybrid/build/Hybrid_Results/AuAu_8.8/1/Sampler}\ } -c General:\ {\ Nevents:\ 1000\ } -o $HOME/codes/smash-vhlle-hybrid/build/Hybrid_Results/AuAu_8.8/1/Afterburner`
which generates 1000 final-state hadronic events based on the same list of sampled hadrons from the previous step.

## Averaged initial state from SMASH
To run the hybrid with averaged initial state from SMASH, one should simply open the corresponding initial-state SMASH config file, e.g.: \
`smash-vhlle-hybrid/configs/smash_initial_conditions_AuAu.yaml` \
and change `Nevents` setting from 1 to a sufficiently large number, e.g. 100.

## (Averaged) initial state from TrENTo
Clone a fork of TrENTo code from: `git clone git@github.com:jakubcimerman/trento.git` , compile and run it to produce the initial state tables: `./trento --output events`. As a result, `events` subdirectory will contain the output profiles in a plain-text format.