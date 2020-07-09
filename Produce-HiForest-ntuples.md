* Clone HeavyIonsAnalysis, RecoBTag, RecoHI, RecoJets and RecoVertex modules from this repo to CMSSW_10_3_4/src 
* `export SCRAM_ARCH=slc7_amd64_gcc700`
* cd HeavyIonsAnalysis/JetAnalysis/python/jets
* ./makeJetSequences.sh
* cd ../../../..
* Compile them with `scram b -j 16`
* `cd HeavyIonAnalyis/PhotonAnalysis/test`
* in _crabConfig_xxx.py_ 
	* set dataset names:
	```
	config.General.requestName
	config.Data.outputPrimaryDataset 
	config.Data.outputDatasetTag
	```
	* input file name: `config.Data.userInputFiles`
	* make sure to point to correct macro in `config.JobType.psetName`:
		* for MC: runForestAOD_pponAA_MC_103X.py
		* for data: runForestAOD_pponAA_DATA_103X.py
* provide input file list, each enrty should start with `/store/`,
* if you don't have crab already set up, run `source /cvmfs/cms.cern.ch/crab3/crab.sh`
* submit the crab jobs with `crab submit -c crabConfig_xxx.py` 
* **HiForest for EmptyBx events:** 
        Change dataset name to `/HIEmptyBX/HIRun2018A-27Feb2019-v1/AOD` in crabConfig_data.py and set other variables as before. 
	```
	config.General.requestName
	config.Data.outputPrimaryDataset 
	config.Data.outputDatasetTag
	```

## Pixel track trees from official samples
* using `analysis/runEventList.cpp`, produce a list of events passing trigger (or some other loose selection, using skimmed trees). We don't need to process the full millions of events of the official samples, only the ones passing some loose selection (e.g. trigger selection).
* go to a CMSSW release, 10_3_5 (10_3_4 won't work), where our pixel track ntuple code is available.
* edit `HeavyIonsAnalysis/PhotonAnalysis/test/batch_GSDRntuple_wpixtrk.sh`: check all paths and update them to your needs.
* edit `HeavyIonsAnalysis/PhotonAnalysis/test/condorConfig_GSDRntuple_wpixtrk.sub`: check all paths and update them to your needs. Do not forget to also update the submit command at the very end: the number of jobs should match the number of events in your event list (number of jobs = (number of events in the list / 4000) + 1).
* `condor_submit HeavyIonsAnalysis/PhotonAnalysis/test/condorConfig_GSDRntuple_wpixtrk.sub`
* jobs should take a few hours to run. Only very few should fail, they can be resubmitted "by hand" by forcing a particular number for the "skip" parameter in `condorConfig_GSDRntuple_wpixtrk.sub` instead of `$(ProcId)`.