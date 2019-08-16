In order to generate plots used to determine photon/electron identification cuts, [build the analysis toolkit](https://github.com/jniedzie/LightByLight2018/wiki/Building-analysis-toolkit) first.

#### Single file

Then, to run it on a single file (one per sample):
* `cd analysis`,
* open `preparePhotonIDplots.cpp` or `prepareElectronIDplots.cpp`, set _configPath_ variable if you want to use a config different than the default one (but probably there's no need to do that), set _outputPath_,
* verify that variables in `configs/efficiencies.md` (or your custom config) are ok,
* open `include/Helpers.hpp` and check the following:
	* triggerNamesLbL - should list all possible triggers for LbL,
	* inFileNames - entry for `kMClbl` should point to the ntuple with LbL events,
	* caloNoiseThreshold - check if noise thresholds are set correctly,
* after applying all changes, build again with `make -j8`
* run `./preparePhotonIDplots` or `./prepareElectronIDplots` to generate histograms,
* to create better looking plots, use `drawPhotonIDplots.C` or `drawElectronIDplots.C` marco in `analysis/plottingMacros`.

#### Multiple files

To run with Condor on multiple files:
* make sure that you work from lxplus, 
* prepare everything like for running on a single file,
* go to `analysis/condor` and update paths in `runPhotonIDplots.sh`/`runElectronIDplots.sh`,
* modify number of jobs in `runPhotonIDplots.sub`/`runElectronIDplots.sub`,
* `condor_submit runPhotonIDplots.sub`/`condor_submit runElectronIDplots.sub`,
* after jobs are done, merge output file with `hadd -k merged_file_name.root path_to_output_files/*root`