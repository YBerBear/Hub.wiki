### TEST 2014-09-16

*  IlMessaggero_XP.cpp was updated: IP address of web server was set to the actual one; hard coded parameters were gathered at the top of the file. Preferably, these values (especially` WEBHOSTIPADDR`) should be read from a config file (except `PAYLOADBUFSIZE`)

*   Monitor3 crashes or cannot start if the folder `C:\...\hub_reports\` does not have "suitable" files

*  "Anterior segment raster" viewport was empty for a while after starting: likely caused by grouping of the samples too close around their average value hence not using the internal space of the view port but concentrating next to its bottom instead: averaging to be reviewed

* "Tandem" `testsample.m -> logtest6.m` redirects output to `C:\...\testsOfGnuPlotAndOctave\debug.txt.` As a consequence, the latter file grows rapidly but remains unused. In function `timeinsec()`, commands "`disp()`" should
*   be reviewed for their utility

*  A roster of all currently used external files and folders needed

*  ***

*   Timeintersim should be run in test in its "random" mode

*   Overall test instruction to be updated


  




