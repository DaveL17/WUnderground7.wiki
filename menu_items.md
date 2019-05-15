In addition to the standard plugin menu items, the Wunderground 7 plugin 
also provides:

![Plugin Menu Items](img/img_plugin_menu_items.png)

- *Enable/Disable All WU Devices*  
Selecting either of these two menu items will turn communication on or off 
for all Wunderground 7 devices at once. This is useful when trying to 
isolate problems. For example, making it easier to disable all devices 
and then re-enable them one-by-one.

- *Refresh Data Now*  
Use this function to initiate a weather data refresh cycle immediately. 
This is essentially equivalent to allowing the plugin to update on its 
own. Selecting this function will not affect the timing of the next 
scheduled data refresh cycle, but it will count as a call to the API 
for each weather location.

- *Write Weather Data to File*  
Use this function to write a full copy of the WU API weather data to a 
file. Selecting this option will reach out to WU’s servers, and the 
resulting JSON data will be written to the following location:  
`/Library/Application Support/Perceptive Automation/Indigo 6/Logs/YYYY-MM-DD Wunderground.txt`.  
This facility will likely not be needed very often, but can help in 
tracking down bugs. Selecting this function will not affect the timing 
of the next scheduled data refresh cycle, but it will count as a call 
to the API for each weather location.

- *Check for Plugin Updates*  
Use this function to check for plugin updates manually. This option does 
not require you to enable email notification on the Plugin Configuration 
menu or have email features turned on within Indigo. The results of 
this check will be printed to the Indigo log.

- *Toggle Debugging*  
Use this function to turn debugging on or off. If turning debug logging 
on, the debug level will be set to the current debug level preference 
listed under the Plugin Configuration options dialog.
