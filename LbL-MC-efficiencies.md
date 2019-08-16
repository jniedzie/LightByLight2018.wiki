### LbL MC efficiencies

* [Build the analysis toolkit](https://github.com/jniedzie/LightByLight2018/wiki/Building-analysis-toolkit)
* `cd analysis`
* open `getEfficienciesLbL.cpp` and set configPath variable if you want to use a config different than the default one (but probably there's no need to do that),
* verify that variables in `configs/efficiencies.md` are ok,
* open `include/Helpers.hpp` and check the following:
	* triggerNamesLbL - should list all possible triggers for LbL,
	* inFileNames - entry for `kMClbl` should point to the ntuple with LbL events,
	* caloNoiseThreshold - check if noise thresholds are set correctly,
* after applying all changes, build again with `make -j8`
* run `./getEfficienciesLbL`,
* you should get efficiencies together with errors in the standard ouput and output histograms located in `results/efficienciesLbL.root`,
* to create better looking plots, use `drawEfficienciesLbL.C` marco.