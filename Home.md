**Welcome to the E_ink_dashboard wiki!**
<br><br>

![](https://imgur.com/l3ziapB)
<br>
This a project that uses an E-ink display and a raspberry pi to provide information in the form of a dashboard or an infocenter, it currently provides the following information: 

**Transit:**<br>
-this a tailored module for Vancouver, BC translink system, it provides 2 scheduled times for 4 defined stops each.

**Weather:**<br>
-Provides weather information based on your location and 2 days of forecast.

**Calendar:**<br>
-Monthly calendar showing the current day in a black square.

**Tasklist:**<br>
-this module is a list pulled from a google sheet, which you can share with several people so they can updated and the info will get displayed, I set it up to display a To-Do and a Groceries list

**Meetings:**<br>
-this module pull your google calendar events and shows them by date and time.

**The News:**<br>
-this module provides you 5 news from your country and 5 news from selected sources.

**Currency and Stocks**<br>
-this module provides you with 4 selected currencies, plus a base currency EUR, all converted to your local currency.<br>
-it provides information for Bitcoin an Ethereum.<br>
-Stocks provide information of 5 selected stocks on your local currency.

I created a webserver to be run in the Pi as well so you can modify all your settings without having to go into the settings code, I will provide instructions on how to set it up, it uses flask, WTForms and nginx, so far it works without problems.
 
This work is entirely in Python which I'm still learning, so if you find a bug or an issue please notice me about it.