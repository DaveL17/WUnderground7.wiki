All settings that affect the plugin’s overall operations are found in the Plugin Configuration dialog. 
The settings are divided into six sections: Plugin Settings, Download Settings, Value Precision 
Settings, Alert Logging Settings, Update Notification Settings, and Debug Settings. Let’s look at 
each of these in turn.

![Plugin Configuration Dialog](img/img_plugin_config_dialog.png)

- *Plugin Settings*  
Wunderground 7 Plugin Settings control the main aspects of plugin functionality. There are only two 
main plugin settings: the API Key and Language Preference. The API key is obtained from WU directly, 
through its developer portal. Users must obtain their own key, and enter it into the API Key textfield. 
Users should apply as well as a daily limit apply. More on that later.) I strongly encourage users of 
the plugin to subscribe to WU’s general weather service. This subscription is only US$10 per year and 
provides some support to WU for their great service and hopefully helps to keep the service alive. 
Users should also select their preferred language setting. Language is an API setting; the 
Wunderground 7 Plugin does not implement languages on its own—all plugin menus, settings and device 
states are in English—the setting only affects the WU data returned.

- *Download Settings*  
Wunderground 7 Plugin Download Settings control how often the plugin reaches out for new data and the 
total number of data downloads per day that are allowed. The Interval Setting controls how frequently 
new data are requested. The default is every 15 minutes; however, users may want to download 
information more or less frequently. The maximum number of downloads per day under the free plan is 
limited to 500, but the plugin allows users to specify another limit value (for example, if the user 
chooses to pay WU for a more robust plan.) So, one weather location with a 15 minute frequency results 
in 96 calls to the service each day. Increasing the download frequency to 5 minutes results in 288 
calls per day. Two weather locations at 5 minutes would result in 576 calls, which would be an 
overage. The plugin tries to minimize the number of calls as much as possible. It tries to make the 
fewest possible number of calls based on the users’ preferred settings, but the settings will always 
prevail. For example, two devices with the exact same location specifier will result in only one data 
download. However, ‘IL/Chicago’, ‘KORD’, ‘60601’, and ‘pws:somePwsInChicago’ are all considered to be 
different and will result in individual API calls.

- *Value Display*  
The value precision settings affect how select information is displayed throughout the Indigo user 
interface. There are presently value precision settings for temperatures and humidities. These setting 
control the number of decimal places that will be displayed within the Indigo Item List and on Control 
Pages. There are two settings for temperature values—one for the Indigo Item List and one for the User 
Interface (UI). There is one UI setting for humidity. Changing these values does not affect the 
underlying value of the data; it only affects how the data are displayed.

- *Alert Logging*  
The alert logging settings control whether the Wunderground 7 plugin will print out severe weather 
alerts to the Indigo Log. There are two alert logging settings. The Log Active Alert Messages setting 
controls whether severe weather alerts are written to the log. Checking the box will display alerts in 
the log. The Hide “No Alert” messages setting will suppress log messages when there are no active 
alerts. Checking the box will suppress the No Alert messages. For example, to log severe weather alerts 
but hide messages when there are no active alerts, check both boxes. Regardless of the option selected, 
data on severe weather alerts will be retained within the custom device states for each appropriate 
device.

- *Update Notifications*  
The plugin update notification settings tell the plugin to alert you when a new version of the plugin 
is available. To enable notifications, check the appropriate box and enter a valid email address. This 
facility also requires that the user enable Indigo’s ability to send and receive email messages. The 
plugin does not send messages on its own or collect any information about usage. All personal 
information is stored on the user’s machine.

- *Debugging*  
If things aren’t working the way that you expect them to, 
turning on the debugging facility within the plugin can help 
us isolate the cause, and the output is tremendously useful 
when reporting bugs. There are five levels of debug 
logging messages:  
  - **Debugging Messages** - step by step plugin logging.
  - **Informational Messages** - Useful information about plugin health.
  - **Warning Messages** - Typcially temporary conditions.
  - **Error Messages** - Conditions you might want to address.
  - **Critical Errors Only** - errors that should probably be reported.

***Note!*** Always use caution when posting debug output to a public place
as user names, passwords, API keys and other sensitive 
information may be included.
