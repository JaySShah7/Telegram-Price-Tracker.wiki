Welcome to the Telegram-Price-Tracker wiki!

This bot uses the python-telegram-bot wrapper to manage the bot. Sqlite3 is used for database management, and BeautifulSoup for HTML parsing.

A file `AuthInfo.py` needs to be created to store the API token of the bot.

All functions are located in the class `PriceTracker`. 
The function `InitiateHandlers()` initiates all message handlers to communicate with the Telegram servers. 
The function `DatabaseAutoupdater()` updates the database and sends notifications out. Default update frequency is 12 hours.


