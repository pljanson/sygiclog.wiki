# Using

## Running on a single log file:

`E:\Temp>sygiclog.exe 120413_074738.log tzc-2 wait`  
`Sygiclog v1.4.0, log 2 gpx`  
`SygicTravelbookLog inputfile 120413_074738.log created at:8-8-2012 21:19:46`  
`Options: [tzcSHH:MM][wait]`  
`120413_074738.log wrote : 286 trkpt`  
`Hit a key to close`  

## Running on all log files in this directory:

`E:\Temp>sygiclog.exe all tzc-2 wait`  
`Sygiclog v1.4.0, log 2 gpx`  
`SygicTravelbookLog inputfile all created at:8-8-2012 21:21:11`  
`Options: [all]  [tzcSHH:MM][wait]`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\110715_075330.log wrote : 8967 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120413_074738.log wrote : 286 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120414_112544.log wrote : 78 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120418_074150.log wrote : 505 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120520_113917.log wrote : 1592 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120528_114812.log wrote : 761 trkpt`  
`E:\projects\SygicLog\Sygiclog\sygiclog\bin\Debug\120530_090514.log wrote : 662 trkpt`  
`number of logs parsed = 7,      7 suceeded,     0 Failed.`  
`Hit a key to close`  

## And of course the "manual" or usage options:

`E:\Temp>sygiclog.exe`  
`Sygiclog v1.4.0`  
`The sygic travelbook log file 2 gpx convertor.`  
`Usage: sygiclog.exe [log_file|all] [xml] [validate] [gpxext] [wait] [log]`  
* `         [log_file] the log file`  
* `         [all]      for all log files in this directory`  
* `         [tzcSHH:MM]   timezone correction. S Sign, H Hours, M Minutes`  
* `         [xml]      the gpx file will get the .gpx.xml extension`  
* `         [validate] validate the output file`  
* `         [gpxext]   use GPX extensions for additional data`  
* `         [wait]     wait for use input before closing console`  
* `         [log]      create a txt logfile`  
`Please provide a inputfile or "all" as the first argument.`  

`Example:`  
`sygiclog.exe .\travelbook.log`  

`TZC Time Zone Correction:`  
`CET = UTC+1:00 So the TZC is -1:00! So tzc-1`  
`CET+DST = UTC+2:00 So the TZC is -2:00! So tzc-2`  
`Hit a key to close`  


## Using Validation:

`E:\Temp>sygiclog.exe 120413_074738.log validate wait`  
`Sygiclog v1.4.0, log 2 gpx`  
`SygicTravelbookLog inputfile 120413_074738.log created at:8-8-2012 21:15:47`  
`Options: [validate][wait]`  
`120413_074738.log wrote : 286 trkpt`  

`[validate]: xml:[.\120413_074738.gpx] with xsd:[./gpx.xsd] with xsdext:[]`  
            `Validation completed successfully.`  
`Hit a key to close`  

