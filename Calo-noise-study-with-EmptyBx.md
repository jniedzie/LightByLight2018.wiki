### Preparing energy histograms

* Login to lxplus7 (with centos7)
* Go to `caloNoiseStudy` and compile binaries with `./build.sh`
* Create a list of hiforest files to be processed and put it in `input_filelist.txt` (make sure that each entry starts wit _/store/_)
* Create output, error and log directories: `mkdir -p output error log`
* Modify paths in the top section of the `run_calo_study.sh` script
* Open _condorConfig.sub_ file and change number next to _queue_ to the desired number of files to process
* Submit jobs: `condor_submit condorConfig.sub`

* Location of EmptyBx events: /eos/cms/store/group/phys_heavyions/rchudasa/lbyl_2018/HIEmptyBX/ntuples/HIEmptyBX/ntuples_emptyBx_castor_pixel_branches/210803_040945/0000

