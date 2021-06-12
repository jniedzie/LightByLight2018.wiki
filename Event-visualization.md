https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookPickEvents

pickevents_diphoton.txt contains run number, lumi section and event number. 

edmPickEvents.py "/HIForward/HIRun2018A-ForLByL-v2/AOD" pickevents_diphoton.txt --crab

after setting the crab environment

crab submit -c pickevents_crab.py

Once the CRAB job finishes successfully, you can get the output ROOT file in the craboutput /res directory with following command. 

crab getoutput


