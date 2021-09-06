* Check the crab report to estimate how much lumi available: `crab report -d crab_projects/name_of_the_project`, it creates the processedLumis.json in crab_projects/name_of_the_project/results repo
* To check the lumi: run brilcalc using following command at lxplus
	*  `export PATH=$HOME/.local/bin:/cvmfs/cms-bril.cern.ch/brilconda/bin:$PATH`
	*  `pip install --user --upgrade brilws`
	*  `brilcalc lumi --normtag /cvmfs/cms-bril.cern.ch/cms-lumi-pog/Normtags/normtag_BRIL.json -i processedLumis.json --hltpath HLT_HIUPC_DoubleEG2_NotMBHF2AND_v1 `
	*  Luminosity taking into account DoubleEG2 trigger with Castor info: 1639.207542578 1/mub
