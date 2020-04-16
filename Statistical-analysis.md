# Statistical analysis

## Setup
See https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/

### CC7 release `CMSSW_10_2_X` - recommended version

Setting up the environment (once):

```sh
export SCRAM_ARCH=slc7_amd64_gcc700
cmsrel CMSSW_10_2_13
cd CMSSW_10_2_13/src
cmsenv
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
```
Update to a reccomended tag - currently the reccomended tag is **v8.1.0**: [see release notes](https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit/releases/tag/v8.1.0)

```sh
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v8.1.0
scramv1 b clean; scramv1 b # always make a clean build
```
Once this is done, copy the files from `stat_analysis` in this `LightByLight2018` repository into the CMSSW area we just created (e.g. to `$CMSSW_BASE/src/HiggsAnalysis/CombinedLimit/test/LightByLight`)

## Using the files for Light-by-light
### ALP limits
See `stat_analysis/limits.sh`


### Significance
See `stat_analysis/signifs.sh`