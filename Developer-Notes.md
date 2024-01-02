# Where to get weather data

The nicest APIs are available from Weather Channel and accuweather.  This app initially used Weather Channel data around 2015-ish?   Then switched to accuweather around 2019 when the Weather Channel data became too restricted (not free).   The accuweather data is free only for first 50 requests a day.  It is cached server-side so is generally enough for two requests an hour (hourly and daily data) but is limited and I sometimes knock it over while developing/testing and can't leave test server up.  

The National Weather Service provides data, though only the alerts API has been historically reliable / stable.  The animated radar gif of the local weather station (Wakefield) is neat, but the URL has changed without warning over the years.  There are numerous APIs at the NWS and most are half-baked, unreliable, incomplete, slow, or overly complicated.   Initially I attempted to use NWS data exclusively but it wasn't sufficient.  Circling back a decade later it looks like it might be useable now for forecast data.  The endpoints I've stumbled on so far include:

| URL| Description |
|----|-------------|
| [api.weather.gov/alerts](https://api.weather.gov/alerts/active?zone=VAC700) | Alert data JSON |
| [radar.weather.gov](https://radar.weather.gov/ridge/standard/KAKQ_loop.gif) | Wakefield radar animated image |
| [graphical.weather.gov/.../...ClientByDay.php](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdBrowserClientByDay.php?whichClient=NDFDgenByDay&lat=37.08&lon=-76.51&format=24+hourly&startDate=2024-01-02&numDays=7&Unit=e) | Daily forecast with conditions and icons!  Verbose XML, but otherwise great. |
| [api.weather.gov/zones/forecast](https://api.weather.gov/zones/forecast/VAZ524/forecast) | Day/Evening forecast - old school.  Not super useful as few like this presentation |
| [forecast.weather.gov/MapClick.php](https://forecast.weather.gov/MapClick.php?lat=37.0836&lon=-76.4807&FcstType=digitalDWML) | Hourly forecast for next 48 hours with just about everything EXCEPT condition summary and icons (which are the most important thing).  Dang, almost was nice. |
| [mobile.weather.gov](https://mobile.weather.gov/wtf/MapClick.php?rand=7804.474287807925&lat=37.08&lon=-76.48&FcstType=digitalJSON) | Mobile hourly data;  Not advertised well so literally stumbled on it after trying everything else, but contains actual hourly data with conditions and icons! | 