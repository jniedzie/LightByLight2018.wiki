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

