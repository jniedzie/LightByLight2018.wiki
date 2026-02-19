The official MC production chain for LbyL signal can be found here. [LbyL](https://cms-pdmv-prod.web.cern.ch/mcm/chained_requests?contains=HIN-HINPbPbAutumn18pLHE-00009&page=0&shown=15)

**Step 1: Converting private LHE to root file**

```
cmsrel CMSSW_10_3_2
cd CMSSW_10_3_2/src
cmsDriver.py  --eventcontent LHE --customise Configuration/DataProcessing/Utils.addMonitoring --datatier LHE --conditions 103X_upgrade2018_realistic_HI_v11 --beamspot RealisticPbPbCollision2018 --step NONE --scenario HeavyIons --geometry DB:Extended --era Run2_2018 --python_filename HIN-HINPbPbAutumn18pLHE-00009_1_cfg.py --fileout file:HIN-HINPbPbAutumn18pLHE-00009.root --filein "lhe:19093" --number 1516164 --number_out 1516164 --no_exec --mc
cmsRun HIN-HINPbPbAutumn18pLHE-00009_1_cfg.py
```

**Step 2: Convert LHE root files to GEN-SIM**
```
cmsrel CMSSW_10_3_5
cd CMSSW_10_3_5/src
```

#### Download fragment from McM
```
curl -s -k https://cms-pdmv-prod.web.cern.ch/mcm/public/restapi/requests/get_fragment/HIN-HINPbPbAutumn18GS-00062 --retry 3 --create-dirs -o Configuration/GenProduction/python/HIN-HINPbPbAutumn18GS-00062-fragment.py

cmsDriver.py Configuration/GenProduction/python/HIN-HINPbPbAutumn18GS-00062-fragment.py --eventcontent RAWSIM --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM --conditions 103X_upgrade2018_realistic_HI_v11 --beamspot RealisticPbPbCollision2018 --step GEN,SIM --scenario HeavyIons --geometry DB:Extended --era Run2_2018_pp_on_AA --python_filename HIN-HINPbPbAutumn18GS-00062_1_cfg.py --fileout file:HIN-HINPbPbAutumn18GS-00062.root --filein "dbs:/LbyLSignal_5p02TeV_SuperChic/HINPbPbAutumn18pLHE-LbyL_103X_upgrade2018_realistic_HI_v11-v4/LHE" --number 8505 --number_out 8505 --no_exec --no_exec --mc 
cmsRun HIN-HINPbPbAutumn18GS-00062_1_cfg.py
```

**Step 3: convert GEN-SIM to RAW**
```
cmsrel CMSSW_10_3_4
cd CMSSW_10_3_4/src
cmsDriver.py  --eventcontent RAWSIM --pileup HiMixNoPU --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM-RAW --conditions 103X_upgrade2018_realistic_HI_v11 --step DIGI:pdigi_hi_nogen,L1,DIGI2RAW,HLT:HIon --geometry DB:Extended --era Run2_2018_pp_on_AA --python_filename HIN-HINPbPbAutumn18DR-00185_1_cfg.py --fileout file:HIN-HINPbPbAutumn18DR-00185_0.root --filein "dbs:/LbyLSignal_5p02TeV_SuperChic/HINPbPbAutumn18GS-LbyL_103X_upgrade2018_realistic_HI_v11-v3/GEN-SIM" --number 316 --number_out 316 --no_exec --mc
cmsRun HIN-HINPbPbAutumn18DR-00185_1_cfg.py
```

**Step 4: Convert RAW to AODSIM**

The low-et modified reconstruction thresholds are available in process modifier `egamma_lowPt_exclusive`. 
```
cmsDriver.py  --eventcontent AODSIM --customise Configuration/DataProcessing/Utils.addMonitoring --datatier AODSIM --conditions 103X_upgrade2018_realistic_HI_LowPtPhotonReg_v2 --step RAW2DIGI,L1Reco,RECO --procModifiers egamma_lowPt_exclusive --era Run2_2018 --python_filename HIN-HINPbPbAutumn18DR-00185_2_cfg.py --fileout file:HIN-HINPbPbAutumn18DR-00185.root --filein file:HIN-HINPbPbAutumn18DR-00185_0.root --number 316 --number_out 316 --runUnscheduled --no_exec --mc
cmsRun HIN-HINPbPbAutumn18DR-00185_2_cfg.py
```
