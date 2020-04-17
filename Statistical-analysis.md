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

## General considerations
### Useful documentation
* [combine tool documentation](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/)
* Tutorials: [2017](https://indico.cern.ch/event/677948/#day-2017-11-29), [2019](https://indico.cern.ch/event/859454/)

### combine tool in a nutshell
* The statistical analysis can either be done as a **counting experiment** (which only requires a text datacard) or using **shape information** (which requires both the text datacard and an input file with histograms).
* The statistical analysis can either be done using **asymptotic approximations** (fast, less reliable) or **using toys** (slow, more reliable).
* **Systematic uncertainties** are defined in the last part of the datacard.
* **MC statistical uncertainties** can be accounted for, using the so-called Barlow-Beeston technique ("autoMCStats" in the datacard). 

## Using the files for Light-by-light
### preparing the inputs for ALP limits
* datacards: see e.g. `datacard_ged_hinvmass_axion0.txt`... and combine documentation
* histograms: see `input_hinvmass.root` (since ALP limits use the diphoton mass distribution). This file contains several histograms:
  * data_obs: counts in data (raw counts)
  * lbyl, cep, qed: SM "backgrounds" (names match the process names in the datacard). They correspond to expected counts in data (reco. level), i.e. normalised by their nominal cross section and to the luminosity in data.
  * axionN: same for the axion signal for different masses. For convenience, it could be normalised to a constant dummy cross section (e.g. 1pb): since combine reports results on a signal strength modifier with respect to this cross section, then combine results can directly be interpreted as upper limits on the cross section in pb.
  * see `prepareInputs_axion.C` for an example macro preparing this file.

### ALP limits
See `stat_analysis/limits.sh`

Results can be plotted using a macro like `plotLimits_20180605.C` (manual copy-paste of results from the script above... could be improved)

### preparing the inputs for significance
* counting experiment: see `datacard_ged_counting.txt`... and combine tool documentation.
* shape (using acoplanarity): see `datacard_ged_hacoplanarity.txt`
  * this uses `input_hacoplanarity.root` for histograms. Histograms have the same meaning as explained for ALP limits above. See `prepareInput.C` for an example macro making this file.

### Significance
See `stat_analysis/signifs.sh`

This script has many parts and loops because we used to have different photon reco algorithms, different ways to estimate the significance, etc. The most important lines are the ones after EXPECTED and after OBSERVED. 