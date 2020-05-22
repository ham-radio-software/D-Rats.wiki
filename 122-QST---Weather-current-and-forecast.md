since 0.3.9 the QST weather is now based on openweather APIs for current and forecasts
a new 0.3.9 alfa with an initial substitution of the QST weather api, removing the outdated ones of Weather Underground and introducing the ones for OpenWeather.

In order to use this new feature you have to get your own API key from OpenWeather
https://openweathermap.org/api

and then go and insert it in preferences->chat->api

Then, going to the Chat, create QST area, you can setup the weather QST with 2 options: 
- “Current” will query openweather and provide the current weather in the location (Milano in the example)
- “Forecast” will query openweather and provide the weather forecasts for the next 5 days

To get data in API for both current weather and forecast in Fahrenheit just add units=imperial parameter into your API call like in this example: 

London&units=imperial 

so this will produce a query like:
api.openweathermap.org/data/2.5/weather?q=London&units=imperial

WHEN you have created it, pay attention if the location reported is the one that you expect checking its coordinates!

In the US there are many cities with the same exact name in different states. Also, rarely, there are two cities in the same state with the same name. 

## Getting the right location
The state can be added to provide more accurate location using City,State_code,Country_code , 

e.g. 
using "Sparta,GR" output will be:

`[10:27:03] [My RAT flector (on localhost)] IZ2LXI-L: [QST] Current weather at Sparta - GR lat: 37.08 Lon: 22.43 `
`Conditions: scattered clouds`
`Current Temperature: 23.03 C (73.18 F) `
`Minimum Temperature: 22.93 C (73.00 F) `
`Maximum Temperature: 23.15 C (73.40 F) `
`Humidity: 56 % `
`Pressure: 1015 hpa `
`Wind Speed: 3.60 km/hr`


using "Sparta,MI,US" output will be:
`[10:26:29] [My RAT flector (on localhost)] IZ2LXI-L: [QST] Current weather at Sparta - US lat: 43.16 Lon: -85.71 `
`Conditions: overcast clouds`
`Current Temperature: 14.14 C (57.18 F) `
`Minimum Temperature: 13.48 C (55.99 F) `
`Maximum Temperature: 15.15 C (59.00 F) `
`Humidity: 89 % `
`Pressure: 1017 hpa `
`Wind Speed: 2.51 km/hr`

# Issue with Openweather SSL certificates
Notes from Glen Streker:
The openweathermap function kept returning an SSL Certificate Validation Failed error in the debug.log and would not display the weather information.
Solution: In the Cordana search bar type "Internet Options". When it comes up, go to the Security section and make sure Use SSL 3.0 is checked. Then go into D-Rats Preferences, Chat, and remove the https:// on the openweathermap.org URL and replace with http:// with the s removed. Reboot the system and reload. Under QSTs create an OpenWeather QST. You must use the format "city name,state,country in order for it to work properly. Be aware if calling for forecasts instead of the current weather condition the return will be extensive.
