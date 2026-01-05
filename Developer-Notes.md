# Where to get weather data

The nicest APIs historically have been available from Weather Channel and AccuWeather.  This app initially used Weather Channel data around 2015-ish?   Then switched to AccuWeather around 2019 when the Weather Channel data became too restricted.  As of Fall 2025 AccuWeather is no longer an option for casual use either.  Fortunately the National Weather Service (NWS) forecast data is good enough.

The National Weather Service provides data, though only the alerts API has been historically reliable / stable.  The animated radar gif of the local weather station (Wakefield) is nice, but the URL has changed over the years.  There are numerous APIs at the NWS and most are half-baked, unreliable, incomplete, slow, or overly complicated.   Initially I attempted to use NWS data exclusively but it wasn't sufficient.  Circling back a decade later it looks like it might finally be useable now for forecast data (though it's still not robust or completely classified as "production").  The endpoints I've stumbled on so far include:

## NWS Data APIs
| URL| Description |
|----|-------------|
| [api.weather.gov/alerts](https://api.weather.gov/alerts/active?zone=VAC700) | Alert data JSON |
| [radar.weather.gov](https://radar.weather.gov/ridge/standard/KAKQ_loop.gif) | Wakefield radar animated image |
| [graphical.weather.gov/.../...ClientByDay.php](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdBrowserClientByDay.php?whichClient=NDFDgenByDay&lat=37.08&lon=-76.51&format=24+hourly&startDate=2024-01-02&numDays=7&Unit=e) | Daily forecast with conditions and icons!  Verbose XML, time series don't appear to start at midnight as expected, plus precipitation frequency is separate 12-hour time series instead of 24 hour series as desired. **Note**: You must update begin and end params accordingly. |
| [api.weather.gov/zones/forecast](https://api.weather.gov/zones/forecast/VAZ524/forecast) | Day/Overnight (12 hour - 6am/6pm) forecast by "zone" - old school.  Not super useful as few like this presentation.  Very verbose too.  Zone can be [looked up via lat/lon](https://api.weather.gov/zones?type=land&point=37.09%2C-76.48). |
| [api.weather.gov/gridpoints/...](https://api.weather.gov/gridpoints/AKQ/82,61/forecast/hourly) | You can get a forecast by gridpoint.  This requires you [look up the grid point given a lat/lon](https://api.weather.gov/points/37.09,-76.48) in a two-step process as the grid points don't change frequently, but may change so not confident you can just hard code a specific grid locator.   NWS divides weather data into 2.5km grid apparently.  There is an old school day/overnight type forecast by default (like zone forecast above).  There is an hourly as well, that actually seems reasonably good.  |
| [forecast.weather.gov/MapClick.php...digitalDWML](https://forecast.weather.gov/MapClick.php?lat=37.0836&lon=-76.4807&FcstType=digitalDWML) | Hourly forecast XML for next 48 hours with just about everything EXCEPT condition summary and icons (which are the most important thing).  Dang, almost was nice. |
| [forecast.weather.gov/MapClick.php...json](https://forecast.weather.gov/MapClick.php?lat=37.08358000000004&lon=-76.48064999999997&FcstType=json) | This is a 12 hour forecast (starting at 6 AM/PM) JSON as is commonly found on NWS.  This would be good except everyone is used to 24 hour forecasts nowadays... |
| [graphical.weather.gov/.../...client.php](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdXMLclient.php?whichClient=NDFDgen&lat=37.08&lon=-76.51&product=time-series&begin=2024-01-02T15%3A00%3A00&end=2024-01-04T00%3A00%3A00&Unit=e&temp=temp&qpf=qpf&snow=snow&wspd=wspd&wdir=wdir&sky=sky&wx=wx&icons=icons&rh=rh&conhazo=conhazo&ptotsvrtstm=ptotsvrtstm&wwa=wwa&wgust=wgust) | Hourly XML forecast.  Very wonky though as each additional parameter you add often is assigned to a separate time series that is updated at a different frequency.  For example precipitation probability is updated no more frequently than every 12 hours whereas condition icons are updated every 3 hours.  Frustrating to use and ultimately doesn't cut it.  **Note**: You must update begin and end params accordingly. |
| [mobile.weather.gov](https://mobile.weather.gov/wtf/MapClick.php?rand=7804.474287807925&lat=37.08&lon=-76.48&FcstType=digitalJSON) | Mobile hourly JSON data;  Not advertised well so literally stumbled on it after trying everything else, but contains actual hourly data with conditions and icons!  **NOTE**: This site was [decommissioned June 26, 2024!](https://www.weather.gov/media/notification/pdf_2023_24/scn24-51_mobile_decommissioning.pdf) | 

**Note**: JLab is located at lat,lon: 37.09,-76.48

## See Also
- [NWS API Docs](https://www.weather.gov/documentation/services-web-api)
- [AccuWeather API Docs](https://developer.accuweather.com/)
- [Weather Channel API Docs](https://developer.weather.com/)
- [NWS Icons](https://w1.weather.gov/xml/current_obs/weather.php)
- [NWS XML Request Generator](https://graphical.weather.gov/xml/sample_products/browser_interface/ndfdXML.htm)
- [NWS JSON Request Generator](https://www.weather.gov/documentation/services-web-api)