# Evaluate data source pricing

We’re currently using AlphaVantage for fetching stockprice data, but should consider alternatives going forward:


***
[yfinance](https://github.com/ranaroussi/yfinance)
* Free, but uses Python so would require some work around getting data into our database, possible limit of 9000 requests/20 minutes 
* Great that is free and possible limit is very generous

**Best option if can find a suitable way to use it**
***
[IEX Cloud](https://iexcloud.io/pricing/)
* Free plan - 50,000/month
* Launch /month - 5mil/month + /million additional
* Grow 9/month - 100mil/month + .50/million additional
* Scale 99/month - 2bil/month + .33/million additional
* Great free plan, scales well (nothing else below comes close to Grow’s 100mil/month for 9)

**Next best option after yfinance?**
***
[AlphaVantage](alphavantage.co/premium/)
* Free - 5 API requests/min and 500/day (15k/month)
* 0/month - 30 API requests/min (up to 1.2mil/month)
* 0/month - 120 API requests/min (up to 5mil/month)
* 00/month - 300 API requests/min (up to 13mil/month)
* 50/month - 600 API requests/min (up to 26mil/month)
* 50/month - 1200 API requests/min (up to 52mil/month)

**Good free plan, but doesn’t scale well (i.e. IEX Cloud’s Grow at 9 a month gives more than the 50/month plan here)**
***
[World Trading Data](https://www.worldtradingdata.com/pricing)
* Free - 250/day, 2 stocks per request (7.5k/month)
* Basic /month -5k/day, 5 stocks per request (150k/month)
* Standard 6/month - 50k/day, 10 stocks per request (1.5mil/month)
* Plus 2/month - 250k/day, 25 stocks per request (7.5mil/month)

**Cheap plans, but doesn’t scale up well (i.e. only 7.5mil/month on Plus plan)**
***
[RapidAPI](https://rapidapi.com/apidojo/api/yahoo-finance1/pricing)
* Free - 500/month and 5/second
* Pro 0/month - 10k/month + .002 additional and 5/second
* Ultra 0/month - 50k/month + .001 additional and 5/second
* Mega 00/month - Unlimited and 5/second

**Not many calls per month compared to others**
***