### Build analysis toolkit

* Login to lxplus7 (with centos7), go to top directory of this repo and run these commands:
```
 cd analysis
 . setenv.sh
 cmake .
 make -j8
```
* if everything went well, you should see executables such as "getDiphotonEfficiency" ready to run.