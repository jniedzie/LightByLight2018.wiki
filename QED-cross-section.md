# Instructions for the QED cross section code

All files are in `QEDnorm`

* `mainData_chexcl_nochg.C`: fill a small tree for data which will be the input of `qedNorm.C`
* `mainMC_chexcl_nochg.C`: same as above, for MC
   * both can be run on condor with `condorConfig.sub`
*  qedNorm.C`: main file for the QED cross section. It fits the acoplanarity distribution and uses its "core" to extract a number of events and estimate the cross section, given the luimnosity (or the luminosity, given the cross section). Parameters are given in the beginning:
   * `excleff`: efficiency for exclusivity, with stat and syst errors. As always in the 2015 data analysis, numbers are given separately for the hybrid matrix and GED algorithms.
   * `xsec_3_53`: theoretical cross section, given generator-level cuts (here 3_53 stands for 3<M<53 GeV)
   * `sf`: these are scale factors, averaged over the kinematic range
   * `ngen`: number of generated events in MC
   * `acop_cut`: maximum acoplanarity (for plotting)
   * `glob_syst`: global uncertainty (from scale factors, for plotting)
   * NB: the macro contains a function `SFuncert()`, which aim is to propagate the ET-dependent uncertainty on scale factors to the QED kinematics. 
* `plotQED.C`: produce the data vs MC plots