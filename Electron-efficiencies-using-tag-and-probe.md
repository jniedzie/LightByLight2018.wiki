# Electron efficiencies using tag and probe

This page is about computing efficiencies for electrons, using the QED process and the tag-and-probe method. A "good" electron (passing all analysis cuts and matched to the desired trigger, i.e. SingleEG5) is selected as a "tag", and an inner track back-to-back with it is used as a "probe". Then we check whether this track is matched with an electron, whether this electron passes ID cuts, whether it is matched to an L1 EG, whether the event passes exclusivity cuts, etc.

## compile and run the code making the tnp tree
The code is located in `analysis/getEfficienciesQED_tnpEC.cpp`. To prepare the tool need for that, [build the analysis toolkit](https://github.com/jniedzie/LightByLight2018/wiki/Building-analysis-toolkit) first. 

If you look into the code, you will find that it defines tag variables (starting with `tag_`), tag-probe pair variables (starting with `pair_`), flags defining whether the probe or the event passes certain cuts (starting with `ok_`). Kinematic variables (pt, eta, phi...) that do not start with `tag_` or `pair_` correspond to the probe (i.e. inner track).

### Single file

Then, to run it on a single file (one per sample):
* `cd analysis`,
* open `getEfficienciesQED.cpp`, set _configPath_ variable if you want to use a config different than the default one (but probably there's no need to do that), set _outputPath_,
* verify that variables in `configs/efficiencies.md` (or your custom config) are ok,
* open `include/Helpers.hpp` and check the following:
	* triggerNamesLbL - should list all possible triggers for LbL,
	* inFileNames - entry for `kMClbl` should point to the ntuple with LbL events,
	* caloNoiseThreshold - check if noise thresholds are set correctly,
* after applying all changes, build again with `make -j8`
* run `./getEfficienciesQED`.

### Multiple files

To run with Condor on multiple files:
* make sure that you work from lxplus, 
* prepare everything like for running on a single file,
* go to `analysis/condor` and update paths in `runEfficienciesQED_tnpEC.sh`. 
* modify number of jobs in `runEfficienciesQED_tnpEC.sub`,
* `condor_submit runEfficienciesQED_tnpEC.sub`,
* after jobs are done, merge output file with `hadd -k merged_file_name.root path_to_output_files/efficiencies*root`


## fitting distributions to get efficiencies
The efficiencies are obtained using the old muon POG tool (there are probably better ways to do it, but I am using what I know...). It is available [in CMSSW](https://github.com/cms-sw/cmssw/tree/master/PhysicsTools/TagAndProbe). You need to set up a CMSSW release first (e.g. CMSSW_11_1_0 but it can be anything really) and run `cmsenv` there. Then:
* `cd TnP # from the LightByLight2018 base directory`
* To run the fits for electron Reconstruction + identification efficiency: `cmsRun tp_Ana_recoID_EG3.py Data`
* To run the fits for electron L1 double EG2 efficiency: `cmsRun tp_Ana_trig_EG5.py Data`
  * Replace Data with MC if you want MC
  * there is also a macro for trigger
  * macros for other efficiencies need to be written
  * Use `SCEt` for `tp_Ana_trig_EG5.py` and `pt` for `tp_Ana_recoID_EG3.py` , `abseta`, `pair_mass`, `pair_pt`, `tag_pt` variables in to update the cuts 
* To draw plots for electron reconstruction + ID (data and MC together): `root -l -b -q TnPEffDraw.C`
* To draw plots for electron L1 double EG2 (data and MC together): `root -l -b -q TnPEffDraw_trig.C`