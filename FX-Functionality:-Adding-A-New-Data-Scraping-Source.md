## Introduction
Our system scrapes from various exchange rate sources to generate our own competitive bid and ask prices. If you refer to [the exchange api folder](https://github.com/MarkdaleMGMT/transaction-methods/tree/master/app/exchanges), notice how we have a file for each exchange rate source. This tutorial will help you go through the process of adding a new source to this list. I will be walking you through with an example using the freebitcoins exchange rate market in order to rates from Clams to Bitcoins, specifically from this [link](https://freebitcoins.com/xchange/market/BTC_CLAM)

![We want to get the 2 highlighted numbers](https://i.imgur.com/365GyuT.jpg)

## Part 1: Exploring the source

To extract the information that we want, we should explore the available resources that the site provides us already. I will briefly explain 3 ways you can extract data from the site.

* Most times, these sites will have open API that we can use to extract the information from. In this case, looking through the freebitcoins FAQ leads us to their [API documentation](https://github.com/FreeBitcoins-com/docs/blob/master/xchange-api-offical-docs.md)
* In case the site does not have API documentation that you can refer to, we can use _inspect element_ in the browser to determine where the data is retrieved from. From _inspect element_, you can click on the network tab and see a list of incoming resources needed to generate the page. If you look at the list, you can find the API the page calls. Refer to the following [video](https://youtu.be/QprAwfCJ1WA) for a better representation.
* The third step is using node libraries to scrape data from the page's html. This should be only considered if the previous 2 options are not possible.

## Part 2: Creating a file in the Exchange folder

For this step, we'll be using the [API](https://freebitcoins.com/xchange/api/ticker/BTC_CLAM)found from the _inspect element_ method. Let's create freebitcoin.js in the exchange folder.

The code is already explained in [freebitcoin.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/freebitcoins.js), but one thing to remember is that you need to make sure that you import the new source in [exchanges/index.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/index.js). Notice that in this file, every exchange rate source file is referenced similarly.

## Part 3: Backend Integration

Now we want to make sure that the new freebitcoin file we made is registered by the cron-tasks, lets look into [foreign_exchange/scrape_fx_rate.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/freebitcoins.js). Notice that in the `update_fx_raw_rates` function, there is an _if_ statement corresponding to each exchange rate source found in the exchange folder before. Let's create one for freebitcoins also.

## Part 4: Database Integration
This step revolves making changes to 2 tables in the database, so lets log in to PHPMyAdmin first.
### api_info table
Let's create a row for freebitcoins. Like the other sources, this row will have a type = "exchange". We'll fill the description with "freebitcoins". Since the API did not use an API key or secret token, we'll leave those empty. Now we'll fill the base-url as `https://freebitcoins.com/xchange/api/ticker`, remembering the full API address was `https://freebitcoins.com/xchange/api/ticker/BTC_CLAM`

### fx_weight table
Let's create a row for freebitcoins here as well. Like the other rows, we'll keep frequency_min and weight as 15 and 1 respectively. Since freebitcoins converts the value of Clams into Bitcoins we'll be set that to CLAM_BTC accordingly. This part is important as this is the value that is passed as the argument to param in [freebitcoin.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/freebitcoins.js)

### fx_path table
Ensure this table is populated.

## Part 5: Restarting the server

Let's make sure we're in the FullDeployment server by typing 
```
cd ~/FullDeployment
```
Now restart the server by typing the following command:

```
sh restartServer.sh transaction-methods
```
## Ending Notes:
You should be able to see new rates being scraped from your new source after 15 mins.
![](https://i.imgur.com/n1FdrCf.jpg)

Please look into how the other sources are scraped also from their respective files in the exchanges folder. It will give you insight when approaching similar sites.