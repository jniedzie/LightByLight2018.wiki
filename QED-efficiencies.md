### QED MC efficiencies

Calculation of QED efficiencies covers the following topics:
* reconstruction and identification efficiency,
* trigger efficiency,
* charged exclusivity efficiency,
* neutral exclusivity efficiency.

In order to calculate those efficiencies, one needs to analyze the data and QED MC samples (SuperChic or Starlight). To prepare the tool need for that, [build the analysis toolkit](https://github.com/jniedzie/LightByLight2018/wiki/Building-analysis-toolkit) first.

Then, to run it on a single file (one per sample):
* `cd analysis`,
* open `getEfficienciesQED.cpp`, set _configPath_ variable if you want to use a config different than the default one (but probably there's no need to do that), set _outputPath_,
* verify that variables in `configs/efficiencies.md` (or your custom config) are ok,
* open `include/Helpers.hpp` and check the following:
	* triggerNamesLbL - should list all possible triggers for LbL,
	* inFileNames - entry for `kMClbl` should point to the ntuple with LbL events,
	* caloNoiseThreshold - check if noise thresholds are set correctly,
* after applying all changes, build again with `make -j8`
* run `./getEfficienciesQED`,
* you should get efficiencies together with errors in the standard ouput and output histograms located in `results/efficienciesQED.root`,
* to create better looking plots, use `drawEfficienciesQED.C` marco in `analysis/plottingMacros`.

To run with Condor on multiple files, make sure that you work from lxplus. Go to `analysis.condor` and update paths in `runEfficienciesQED.sh`. Modify number of jobs in `runEfficienciesQED.sub`. Then, just submit condor jobs with `condor_submit runEfficienciesQED.sub`.