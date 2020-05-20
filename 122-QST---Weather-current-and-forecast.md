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

The state can be added to provide more accurate location using City,State_code,Country_code , e.g. using "Dayton,OH,US". 