Here a little program that transforms sygic travelbook log files into GPX files.  
It is a .NET 4.0 commandline program.  

Thanks to Jirí Meluzín from "Sygic Aura Log Extractor" for the first code [auralogextractor.appspot.com](auralogextractor.appspot.com).  
And thanks to Marian Holler (Product manager) from Sygic for posting information on their forum.  

Sygic log files have versions for their format. I started with version 2 and they are now at version 5.
Earlier version of sygiclog were not finished, but it works for travel book files from my SGS2 android 4.0.3 till 4.2 with Sygic 12.1.0 & 11.2.6, and an older version I used on android 2.3.x. Especially the time creation was not yet understood by me, and currently completely based on the aura extractor code. 
Since Sygic logfiles are at version 4, I understand the time information better. Sygic keeps improving, and the time now looks like GPX with timezone code, where it previously was the local phone time.
I'm now using a Samsung Note 3 on Android 4.4 with Sygic 14.3.3 as daily navigation and thus for testing.

I've released it under LGPL-2.1, so just use it or use and improve the code! Or even better, write an android version (I'm investigating this, but haven't started using the development environment yet).

**log output**  
It can generate a logging output txt file for seeing what is done and comparing the HEX data with a hexviewer of the original travelbook file.  
**validation**  
It can validate the output xml immediately to the xsd files.  
**gpx extension**  
It can generate extensions to the gpx 1.1 format for logging the speed.  