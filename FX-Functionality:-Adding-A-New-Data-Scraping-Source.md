### Introduction
Our system scrapes from various exchange rate sources to generate our own competitive bid and ask prices. If you refer to [the exchange api folder](https://github.com/MarkdaleMGMT/transaction-methods/tree/master/app/exchanges), notice how we have a file for each exchange rate source. This tutorial will help you go through the process of adding a new source to this list. I will be walking you through with an example using the freebitcoins exchange rate market in order to rates from Clams to Bitcoins, specifically from this [link](https://freebitcoins.com/xchange/market/BTC_CLAM)

### Part 1: Exploring the source

The first step is to explore what is available from the source.