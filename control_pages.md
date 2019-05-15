#### Using Custom Control Page Images with the WUnderground Plugin

The WUnderground plugin provides a facility to use weather-based icons on control pages. It provides 
several device states that are designed to help with displaying weather-based icons:

- *Current Conditions  - Icon (Day/Night)*  
These icons will vary based on the current weather condition, and whether the Indigo variable value 
"isDaylight" is true or false. In other words,  
`isDaylight = true` - daytime icons will be used  
`isDaylight = false` - nighttime icons will be used

(more on that later.)

- *Current Conditions  - Icon (All Day)*  
These icons will vary based on the current weather condition, but will not vary based on whether it's 
daytime or nighttime.

- *Icon  - (Today, Day 2, Day 3, Day 4)*  
These icons are linked to the current forecast for today and for the next 3 days. These icons will vary 
based on the forecast, but will not vary based on daytime or nighttime.

- *Forecast Device Icons  - (Hour 1, Hour 2, Hour 3...)*  
These icons are linked to the 24 individual 1-hour forecast states within the WUnderground Hourly 
Forecast Device. These icons do not presently vary based on whether it's daytime or nighttime.

You must provide the icons (the picture files) that will be displayed. Indigo does not ship with 
images structured for the WUnderground plugin.

#### Custom Icon Naming

It is important that you follow a very specific naming convention for the icons that will be displayed. 
If you don't follow the proper format, the images won't display as you expect. To begin, find an image 
that you want to use--a sun for example--and give it a name followed by "+.png". Obviously, it needs 
to be a PNG graphic file. Name it thusly: `weather+.png`

You don't have to use "weather", but you should use something appropriate that you will recognize. 
"WUnderground+.png" is an excellent choice. ("Bob+.png" will work, but seems odd...) This will be 
the default image that is displayed when no other image file matches the weather. All other daytime 
(and All Day) icon names use the following format:

| | Weather Conditions Icons | |
|:---:|:---:|:---:|
| ![](img/img_weather_plus_clear.png) | ![](img/img_weather_plus_cloudy.png) | ![](img/img_weather_plus_rain.png) |
| weather+clear.png | weather+cloudy.png | weather+rain.png |
		
Nighttime icon names have the following format:
		
| | Nighttime Weather Conditions Icons | |
|:---:|:---:|:---:|
| ![](img/img_weather_plus_nt_clear.png) | ![](img/img_weather_plus_nt_cloudy.png) | ![](img/img_weather_plus_nt_rain.png) |
| weather+nt_clear.png | weather+nt_cloudy.png | weather+nt_rain.png
		
The forecast condition values are slightly different, but the convention is the same. There are no 
nighttime forecast icons. The filenames are intentionally different so that one set of icons can be 
used for current conditions and another for forecasts (you might want smaller forecast icons, for 
example.)

| | Weather Forecast Icons | |
|:---:|:---:|:---:|
| ![](img/img_weather_forecast_plus_clear.png) | ![](img/img_weather_forecast_plus_cloudy.png) | ![](img/img_weather_forecast_plus_rain.png) |
| forecast+clear.png | forecast+cloudy.png | forecast+chancestorms.png
		
Images should be stored in the following directory (note that X represents the Indigo Version Number: 
`/Library/Application Support/Perceptive Automation/Indigo X/indigoWebServer/images/controls/devices`

There is a full icon set available via the Indigo File Library. [It's located here](http://forums.indigodomo.com/viewtopic.php?f=149&t=13865).

Weather Underground provides several sets of icons that you can use if you wish. [It's located here](http://www.wunderground.com/weather/api/d/docs?d=resources/icon-sets).

The complete list of condition and forecast phrases that Weather Underground may provide [is located here]( 
http://www.wunderground.com/weather/api/d/docs?d=resources/phrase-glossary). Note that the 
WUnderground plugin does not use all of these values. Presently, it uses Wind Direction, Current 
Condition and Forecast values.

You can find lots of icons online that are free to use (I use icons from the Icon Archive)

#### Control Page Use

To use the icons in a control page, insert a new control with the following settings:

- ***Display:*** [Device State]
- ***For:*** [Your Weather Device] [Current Conditions - Icon (Day/Night)]
- ***As Image:*** [weather+.png]

and set the remainder of the settings as you wish. Here's another example (for today's forecast icon):

- ***Display:*** [Device State]
- ***For:*** [Your Weather Device] / [Icon - Today]
- ***As Image:*** [forecast+.png] 

and Indigo will take care of the rest. Once you get the hang of it, it's actually very straightforward 
and you can extend the functionality even further. You might use icons for the chance of precipitation 
(precip+.png, precip+10.png, precip+20.png, ...) or for wind direction (wind+.png, wind+North.png, 
wind+NNE.png, ...) Go nuts!

For more information on Indigo Image naming conventions, see the [Indigo Image Heuristics Wiki Page](http://wiki.indigodomo.com/doku.php?id=cp_custom_images).
