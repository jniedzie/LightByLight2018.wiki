**MC samples reconstruction before low-ET reco was implemented officially in CMSSW**

0. Connect to lxplus6.
1. Set CMSSW environment, pull modifications in reconstruction, build:

```
cd CMSSW_10_3_2/src
cmsenv
git cms-merge-topic rchudasa:LightByLightMod_1032
scram b -j8
```

2. Prepare scripts and submit jobs:

* Go to the correct directory depending on the step you want to run:
	`MC_reconstruction/reco_step/sample_type/`
* In _crabConfig.py_ check and modify if needed the following:
	* name for the dataset you want to process (ideally followig convension used for all the other samples):
	```
	config.General.requestName
	config.Data.outputPrimaryDataset 
	config.Data.outputDatasetTag
	```
	* the output path: `config.Data.outLFNDirBase`
* Update the list of input files in _input.txt_ file if needed. Each entry should begin with `/store/` rather than `/eos/cms/store/`!!!
* If you don't have crab already set up, run `source /cvmfs/cms.cern.ch/crab3/crab.sh`
* Then submit the crab jobs with `crab submit -c crabConfig.py` 

* if you need to resubmit failed jobs, run `crab resubmit -d crab_projects/job_name/`

* Command used to generate reco scipt:
```
cmsDriver.py step3 --mc --eventcontent AODSIM --datatier AODSIM --conditions 103X_upgrade2018_realistic_HI_v11 --step RAW2DIGI,L1Reco,RECO --geometry DB:Extended --era Run2_2018,lightByLightLowPt --customise Configuration/DataProcessing/Utils.addMonitoring --customise_commands 'process.AODSIMoutput.outputCommands.extend(["keep *_towerMaker_*_*", "keep *_siPixelRecHits_*_*", "keep *_siPixelClusters_*_*","keep *_g4SimHits_*_*"])' -n -1 --no_exec 
```