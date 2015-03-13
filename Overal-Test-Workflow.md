# THE TEST

## Tried Scenarios
The instruction below applies to two basic scenarios: (1) _Cirrus Software_ and _Test Partner_ script `AckRand` are used (this scenario can potentially be replaced with another one where an operator performs multiple repetitive “life” image acquisition and savings), (2) `Timeintersim` utility is used.
Scenario (2) was tested on September 16, 2014.

## Order of actions
Step 1:  
*          Scenario 1: _Cirrus Software_ started, acquisition screen is open.
*          Scenario 2: no actions are required.

Step 2: Apache web server started (`C:\Apache24\Bin\httpd` or `C:\Apache\Bin\httpd`)

Step 3: _Octave_ started on the Apache-hosting machine

Step 4: On the Apache-hosting machine, folder `C:\Stopit` exists and is empty

Step 5: 
* Scenario 1:  on the _Cirrus_ hosting platform or _Cirrus_ instrument, _Test Partner_ is installed, open, and script `AckRand` started  (on _Cirrus_ instrument, the sensor must be covered with a coin so that only “_OS_” part of scan list is active in the _Acquisition_ screen)

* Scenario 2: `Timeintersim` (configured, if necessary,) started on the platform simulating a running _Cirrus _software application 

Step 6: `IlMessaggero_5000|[4000|XP|V7]` started either on Cirrus instrument or on the platform simulating running Cirrus software application (`C:\temp\IlMessaggero_5000.exe`)

Step 7: On the Apache-hosting machine, in _Octave_ interactive shell, `testsample` launched (thus launching the “tandem” `testsample`--> `logtest6`)  (`C:\Eugene\TestsOfGnuplotAndOctave\testsample.m, C:\Eugene\TestsOfGnuplotAndOctave\logtest6.m`)

Step 8: On the Apache-hosting machine, `monitor3` launched (`monitor3.exe` can reside in any folder; presently, its “working” directory is `C:\Eugene\Monitor\`, along with sub-folders “`data`”, “`lib`”, and “`source`”.) 

##  Folders used on the Apache-hosting machine
`C:\stopit\` :   “tandem” `testsample --> logtest6` runs as long as that folder is empty; to terminate the “tandem”, place any file or sub-folder in that folder

`C:\Eugene\TestsOfGnuplotAndOctave\Logs`: 	local copies of the log file(s) passed sent by `IlMessaggero_5000|[4000|XP|V7]` are saved in that folder; each copy is named compliant to the following format
	`Local_Copy__timestamp_.txt`, where `_timestamp_` is the “current calendar time encoded as `time_t` object (current calendar time of the system – 32-bit signed integer holding the number of seconds since the Epoch (00:00 January 1, 1970 UTC; see http://en.cppreference.com/w/c/chrono/time)”

`C:\Eugene\TestsOfGnuplotAndOctave\hub_reports`:  processed reports, created by `IlCorriere `(`C:\Apache|[24]\bin\IlCorriere.cgi`) based on “raw” local copies (see above) 

`C:\Eugene\TestsOfGnuplotAndOctave\Logs`: each processed (hub) report is name following the format below: `report__timestamp_.txt`, where the “`_timestamp_`” part is, in turn, formatted as “`yyyymmddhhiiss`”. For example, the processing file `report_20140916151709.txt` was created on September 16, 2014, at 15:17:09 (15 hours 17 minutes 9 seconds = 3 hours, 17 min, 9 sec PM).

`Timeintersim` and its dependencies are described in _Timeinersim external files and dependencies_

## Test execution and termination
Once a file or folder is created in `C:\Stopit` on the Apache-hosting machine, the “tandem” `testsample --> logtest6` keeps running until it detects presence of that new file or folder. Delay between the instance of creation of that file/folder and its detection depends on the number of log files in the folder `C:\Eugene\TestsOfGnuPlotAndOctave\logs` (hence the need for either (a) more frequent check of the sub-folder `C:\Stopit` OR (b) a limit on number of files processed (“attended”) by `logtest6.m`. A possible implementation of the option (b) may include periodic “purge” of the older local copies).


