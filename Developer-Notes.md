# Where to get weather data

The nicest APIs historically have been available from Weather Channel and AccuWeather.  This app initially used Weather Channel data around 2015-ish?   Then switched to AccuWeather around 2019 when the Weather Channel data became too restricted.   The free API-Key AccuWeather data is good only for the first 50 requests a day (casually observed to reset at 3pm EST?).  This app caches responses server-side so is generally enough for two requests an hour (hourly and daily forecasts).  This is limited and I sometimes knock it over while developing/testing and therefore can't leave a test server up.  A fallback to the National Weather Service (NWS) forecast data is in place.

The National Weather Service provides data, though only the alerts API has been historically reliable / stable.  The animated radar gif of the local weather station (Wakefield) is nice, but the URL has changed over the years.  There are numerous APIs at the NWS and most are half-baked, unreliable, incomplete, slow, or overly complicated.   Initially I attempted to use NWS data exclusively but it wasn't sufficient.  Circling back a decade later it looks like it might finally be useable now for forecast data (though it's still not robust or completely classified as "production").  The endpoints I've stumbled on so far include:

## NWS Data APIs
| URL| Description |
|----|-------------|
| [api.weather.gov/alerts](https://api.weather.gov/alerts/active?zone=VAC700) | Alert data JSON |
| [radar.weather.gov](https://radar.weather.gov/ridge/standard/KAKQ_loop.gif) | Wakefield radar animated image |
| [graphical.weather.gov/.../...ClientByDay.php](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdBrowserClientByDay.php?whichClient=NDFDgenByDay&lat=37.08&lon=-76.51&format=24+hourly&startDate=2024-01-02&numDays=7&Unit=e) | Daily forecast with conditions and icons!  Verbose XML, time series don't appear to start at midnight as expected, plus precipitation frequency is separate 12-hour time series instead of 24 hour series as desired. **Note**: You must update begin and end params accordingly. |
| [api.weather.gov/zones/forecast](https://api.weather.gov/zones/forecast/VAZ524/forecast) | Day/Evening forecast by "zone" - old school.  Not super useful as few like this presentation.  Very verbose too. |
| [api.weather.gov/gridpoints/...](https://api.weather.gov/gridpoints/AKQ/82,61/forecast/hourly) | You can get a forecast by gridpoint.  This requires you [look up the grid point given a lat/lon](https://api.weather.gov/points/37.09,-76.48) in a two-step process as the grid points don't change frequently, but may change so not confident you can just hard code a specific grid locator.   NWS divides weather data into 2.5km grid apparently.  There is an old school afternoon/evening type forecast by default (like zone forecast above).  There is an hourly as well, that actually seems reasonably good.  |
| [forecast.weather.gov/MapClick.php](https://forecast.weather.gov/MapClick.php?lat=37.0836&lon=-76.4807&FcstType=digitalDWML) | Hourly forecast XML for next 48 hours with just about everything EXCEPT condition summary and icons (which are the most important thing).  Dang, almost was nice. |
| [graphical.weather.gov/.../...client.php](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdXMLclient.php?whichClient=NDFDgen&lat=37.08&lon=-76.51&product=time-series&begin=2024-01-02T15%3A00%3A00&end=2024-01-04T00%3A00%3A00&Unit=e&temp=temp&qpf=qpf&snow=snow&wspd=wspd&wdir=wdir&sky=sky&wx=wx&icons=icons&rh=rh&conhazo=conhazo&ptotsvrtstm=ptotsvrtstm&wwa=wwa&wgust=wgust) | Hourly XML forecast.  Very wonky though as each additional parameter you add often is assigned to a separate time series that is updated at a different frequency.  For example precipitation probability is updated no more frequently than every 12 hours whereas condition icons are updated every 3 hours.  Frustrating to use and ultimately doesn't cut it.  **Note**: You must update begin and end params accordingly. |
| [mobile.weather.gov](https://mobile.weather.gov/wtf/MapClick.php?rand=7804.474287807925&lat=37.08&lon=-76.48&FcstType=digitalJSON) | Mobile hourly JSON data;  Not advertised well so literally stumbled on it after trying everything else, but contains actual hourly data with conditions and icons! | 

**Note**: JLab is located at lat,lon: 37.09,-76.48

## See Also
- [AccuWeather API](https://developer.accuweather.com/)
- [NWS Icons](https://w1.weather.gov/xml/current_obs/weather.php)
- [NWS XML Request Generator](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdXML.htm)
- [NWS JSON Request Generator](https://www.weather.gov/documentation/services-web-api)