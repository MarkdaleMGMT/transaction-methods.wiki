### How To Change Spread
Log on to phyMyAdmin

Go into live,tables,fx_path.

Click edit by currency pair you'd like to change the spread

Change spread to new amount.

Then click go on the bottom.

Restart the backend to view changes in the front end.

### What The Tables in the Database Mean

#### fx_path

This table is where the spread between currencies is assigned. The spread is the difference between the buy and ask prices and is set as a percentage.

#### fx_quoted_rates

This table takes the spread defined in the fx_path and quotes prices for buy, ask and mid.


#### fx_raw_rates

This table includes the rates called from other places such as banks.

### fx_user

The FX User transfers the funds when the user makes an exchange. The FX User holds the funds stored on the system and all trades and exchanges goes through it. A transfer or exchange can an amount within the FX user balance. 

#### How to Add a new Data Source for scraping exchange rates

- added a row to the API_info, (type, description, base_URL)
- change FX_weight table, add a new row for the new data source, ensure the from_to makes sense
- you'll need to add a new file for the particular exchange



