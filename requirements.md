The WUnderground 7 plugin requires system resources that should be available with basic OS X 
installations, and should run "out of the box". I can't guarantee compatibility with newer 
versions of the resources listed below,

| Resource | Version|
|:---:|---|
| Indigo | the plugin requires Indigo 7.<br>It is not compatible with prior versions. |
| Internet | the plugin requires Internet access.
| Python | the plugin requires v2.7. |

#### Framework
The framework of the entire pluginEnvironment as it relates to Indigo is very straightforward. Indigo talks through the plugin to the Weather Underground (WU) servers which return formatted JSON data pertaining to individual geographic locations. Communication is bi-directional, and presently happens through routine calls using common Python communication protocols. Plugin users choose a predefined polling interval through a standard plugin configuration setting, the plugin reaches out to the WU servers and requests data, interprets the results and passes the results back to user-defined Wunderground 7 devices (Indigo Custom Devices.)

