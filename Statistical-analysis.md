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

### ALP limits

Producing the limits consists of several steps:
1. produce mass histograms for data, MC backgrounds (LbL, QED, CEP) and ALPs,
2. generate combine cards,
3. run combine and get numerical values of the limits on cross section for each mass point,
4. re-cast limits from cross section to coupling using STARlight,
5. plot limits in both cross section and coupling planes.

Below, each step will be explained.

1. Mass histograms:
* in order to produce mass histograms from ntuples, run prepareBasicPlots from `analysis` directory (either locally or on condor),
* in case you want to get histograms at gen-level for ALPs, use `event_generation/prepareGenLevelALPplots.C`,
* apply correct scaling and put all mass histograms in a single file using `stat_analysis/prepareALPinput.C`.
* an old 2015 macro preparing such histograms: `macros_2015/prepareInputs_axion.C`.

After performing these steps, you should have `stat_analysis/input_hinvmass.root` file which contains several histograms:
* data_obs: counts in data (raw counts),
* lbyl, cep, qed: SM "backgrounds" (names match the process names in the datacard). They correspond to expected counts in data (reco. level), i.e. normalised by their nominal cross section and to the luminosity in data.
* axionN: same for the axion signal for different masses. For convenience, it could be normalised to a constant dummy cross section (e.g. 1pb): since combine reports results on a signal strength modifier with respect to this cross section, then combine results can directly be interpreted as upper limits on the cross section in pb.

2. Combine cards:
* old 2015 datacards can be found in `datacards_2015/datacard_ged_hinvmass_axionX.txt`,
* you need to prepare a datacards for each axion sample,

3. Running combine:
* use `stat_analysis/runCombine.sh` and redirect output to a file:
```
./runCombine.sh > combineOutput.txt
```
* an old script can be found in `macros_2015/limits.sh`.

4. Extract limits on cross section and coupling
* after getting an output from combine, run `root getLimits.C`,
* it will produce two text files: `couplingMassLimits.txt` and `xsecMassLimits.txt`, containing limit on coupling and cross section, respectively, for each mass point.

5. Plot the limits
* for plotting use `plottingMacros/plotALPlimits.C`,
* it uses input files from step 4: copy your file (and give them some meaningful names) to `plottingMacros/aFF_data` and `plottingMacros/aBB_data`. Add lines for these files to `graphParams` vector at the top of the macro,
* notice that this macro takes an argument which determines whether coupling to photons only or to hypercharge as well will be assumed when plotting the limits.
* old 2015 plotting macro: `marcos_2015/plotLimits_20180605.C`.

### Significance

#### preparing the inputs
* counting experiment: see `datacard_ged_counting.txt`... and combine tool documentation.
* shape (using acoplanarity): see `datacard_ged_hacoplanarity.txt`
  * this uses `input_hacoplanarity.root` for histograms. Histograms have the same meaning as explained for ALP limits above. See `prepareInput.C` for an example macro making this file.

#### calculating significance

See `stat_analysis/signifs.sh`

This script has many parts and loops because we used to have different photon reco algorithms, different ways to estimate the significance, etc. The most important lines are the ones after EXPECTED and after OBSERVED. 