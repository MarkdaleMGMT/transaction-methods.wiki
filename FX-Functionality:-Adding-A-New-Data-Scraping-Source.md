### Introduction
Our system scrapes from various exchange rate sources to generate our own competitive bid and ask prices. If you refer to [the exchange api folder](https://github.com/MarkdaleMGMT/transaction-methods/tree/master/app/exchanges), notice how we have a file for each exchange rate source. This tutorial will help you go through the process of adding a new source to this list. I will be walking you through with an example using the freebitcoins exchange rate market in order to rates from Clams to Bitcoins, specifically from this [link](https://freebitcoins.com/xchange/market/BTC_CLAM)

![We want to get the 2 highlighted numbers](https://i.imgur.com/365GyuT.jpg)

### Part 1: Exploring the source

To extract the information that we want, we should explore the available resources that the site provides us already. I will briefly explain 3 ways you can extract data from the site.

* Most times, these sites will have open API that we can use to extract the information from. In this case, looking through the freebitcoins FAQ leads us to their [API documentation](https://github.com/FreeBitcoins-com/docs/blob/master/xchange-api-offical-docs.md)
* In case the site does not have API documentation that you can refer to, we can use _inspect element_ in the browser to determine where the data is retrieved from. From _inspect element_, you can click on the network tab and see a list of incoming resources needed to generate the page. If you look at the list, you can find the API the page calls. Refer to the following [video](https://youtu.be/QprAwfCJ1WA) for a better representation.
* The third step is using node libraries to scrape data from the page's html. This should be only considered if the previous 2 options are not possible.

### Part 2: Creating a file in the Exchange folder

For this step, we'll be using the [API](https://freebitcoins.com/xchange/api/ticker/BTC_CLAM)found from the _inspect element_ method. Let's create freebitcoin.js in the exchange folder.

The code is already explained in [freebitcoin.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/freebitcoins.js), but one thing to remember is that you need to make sure that you import the new source in [exchanges/index.js](https://github.com/MarkdaleMGMT/transaction-methods/blob/develop/app/exchanges/index.js). Notice that in this file, every exchange rate source file is referenced similarly.