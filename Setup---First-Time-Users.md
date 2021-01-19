Welcome to the Portalbot wiki!

![portalbot](https://github.com/portalbot-dev/portalbot/blob/main/Wallpaper.jpg)


This wiki is designed to help you understand the bot better and how you can maximize your profits.
A few features of the bot include:
1. Automatic trading based on a trading algorithm that is proven successful over many years that is still used today by many professional traders in the world today.  Yes, you just need to setup your apis and the bot does all the trading for you with just minor input which we'll discuss.
2. Automatic position sizing based on your risk % (you choose) and your stop loss (you choose) to make sure you dont get carried away and oversize your position which is a mistake made by many new retail traders 
3. Interactive Tradingview chart which can be used to visualize your trades 
4. Telegram bot which alerts you of entering and exiting the trade as well as manually closing them or moving stops if needed
5. Sentiment data which is pulling data from many sources which many top traders in crypto today use
6. Ability to override the bot - not satisfied with the current settings?  Change your risk and leverage as well as your strategy whenever you deem necessary
7. Portfolio management - see how your trades go in terms of pnl daily, weekly and total statistics
8. Integrated backtesting - the bot is hooked up to a backtester which runs weekly so you can guarantee your bot is on the most profitable setting
9. Whitelisting - Don't like to trade a certain pair?  You don't have to. With whitelists at your disposal you can trade your favorite pairs
10. Top 100 Coinmarketcap - BOT is designed to trade any alts that are in the top 100 Coinmarketcap rankings across all available exchanges 
11. Retry strategy - ever wondered why price stops you out and then goes back to your original entry and even goes on a run?  With retry this makes it possible to get back into a trade
12. Control your trades with stop loss strategies - move stop loss to breakeven, set a trailing stop, or even set the stop to the last candle close...you can even move the stop percentages up from where it was to the current price which takes profit to another level!
13. Most bots depend on alerts from Tradingview but with Portalbot you don't need to worry about that as the bot imports the charts and runs the algorithm from within so no need to spend extra money on an expensive Tradingview subscription
14. Future exchanges coming near you!  More exchanges will be deployed each quarter with 5 currently supported 👍 
Bitmex, Binance spot, Binance Futures, BitMEX Testnet, and Binance USA.
15. Mobile responsive site - you can use either Telegram to watch trades or if you need greater control the site can be brought up on any device and any operating system that has a browser


Setting up Portalbot requires a few things:

1. An email address
2. A telegram token and userID
3. An api and secret from one of the 5 exchanges currently supported

Register at the login screen if you haven't done so and verify the email.
I imagine everyone has an email address so we will skip to #2. 

Telegram is basically a messaging app on both iPhone and Android where you can talk and chat with friends 
We've tied this ability to integrate a messaging solution directly into the bot.

In order to get Telegram working with the bot however you must follow these procedures.
1. Please follow the following link:

[Telegram API Token Retrieval](https://www.siteguarding.com/en/how-to-get-telegram-bot-api-token)

2. Write down the api token or cut and paste it into a notebook as you will need this later.

3.  Next you must get the userID from another bot 
The following link shows how to get this:

[USERID Retrieval](https://support.bigonechina.com/hc/en-us/articles/360008014894-How-to-get-the-Telegram-user-ID-)

4. Finally the api and secrets are pretty much the same on all exchanges:

For BitMEX

[BitMEX API Instructions](https://aivia.io/blog/en/how-to-get-an-api-key-on-bitmex-exchange/#:~:text=To%20create%20an%20API%20key,click%20on%20Create%20API%20Key.&text=After%20clicking%20Create%20API%20Key,API%20key%20and%20Secret%20key.)

For Binance

[Binance API Instructions](https://www.binance.com/en/support/faq/360002502072-How-to-create-API)


Make sure you write down or copy and paste them into a notepad as you will need them later.

5.  Enter the Telegram api and userID into the settings page of the bot: Hit save then test to see if its successful.

![Telegram-setup](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20133934.png)

6. Setup the new instance now with the key and secret from your exchange! Don't forget to save

![Instance Setup](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20135619.png)

7. Change your mind about an exchange?  Then you need to delete the instance. Again hit save once you remove.

![Remove instance](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20140710.png)


### Advanced Settings

8. Injector is there to customize your settings such as:
   a. Risk %
   b. Leverage
   c. Stop Loss 
   d. Ema values of the strategy
   e. Timeframe

If you have your own values go right ahead and change it

![Injector settings](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20141058.png)

9. Whitelist is exactly what it means.  If you want to trade a pair, it must be included in the whitelist or else the bot will not trade it!

![whitelist](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20141244.png)

10. Overrides allow you to block the backtester.  The backtester runs every week and changes values according to results.  If you dont want your own custom ema values to be changed, place the pairs into the override container

![overrides](https://github.com/portalbot-dev/portalbot/blob/main/Screenshot%202021-01-19%20141437.png)