In here I will be providing you the links of the API's I used so you can register and get your keys to run the projects <br>

**Transit:** <br>
-this module is tailored to the Vancouver, BC translink system, if you wish to apply it to a different system it will need to be reworked to your system, please let me know if you have a transit system in mind that can be added to it and I'll work on it whenever I can, or give it a try and adjust the code to your needs. <br>
-I use the RTTI system for this module, they provide 1,000 calls per day, so make your calculations so you don't exhaust them <br>
[Translink API](https://developer.translink.ca/) <br>


**Weather:** <br>
-I used Openweather for this, register your api key for the "One Call API", this api provides you 60 calls per minute<br>
[Weather API](https://openweathermap.org/api)<br>

**The News:** <br>
-I used News API, it provides you 100 calls per day, I making 2 calls per hour since I don't expect them to change a lot, but you can adjust the system to do calls at other times as well in the dashboard.py code<br>
[News API](https://newsapi.org/)<br>

**Geolocation:**<br>
-I decided to use a Geolocation API since it provide me the lat, long, country, region and currency codes, it provides you 2,500 calls per day <br>
[Geolocation API](https://ipdata.co/) <br>

**Tasklist:**
-I followed the instructions in this link to create your json file <br>
[Tasklist instructions](https://www.analyticsvidhya.com/blog/2020/07/read-and-update-google-spreadsheets-with-python/)<br>

**Meetings**
-I followed the instructions of the quickstart to create your json file <br>
[Meetings Instructions](https://developers.google.com/calendar/quickstart/python)