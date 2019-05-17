# Multiple Investments, Multiple Currencies

## Functional Documentation

The platform enables users to hold accounts in various investments. Each investment is held in a specific currency.
Investments can be of the nature to but are not limited to portfolios, cryptocurrency miners, gold, etc...

### On Boarding (Sign Up)
To use the services of the platform, a user is required to sign up using a referral code provided by an affiliate.
The user will be asked verify their email address, and will be able to login to the platform once they have done so.

### Investing
When the user has signed up and deposited an amount as an investment, the admin will create an account for the user and deposit the equivalent value (in investment's currency) to user's account. For example, user A would like to invest in clam miner, 60 CAD worth of CLAM coins. The admin will then create an account in clam miner investment, and deposit 10 CLAMS to it (1 CLAM = 6 CAD).  Similarly, the user has the freedom to create accounts and investment in multiple investments.

### Affiliate Marketing
Every user is provided with a referral code which they can use to market the platform to other prospective users. When a new user signs up with a referral code, he is linked to an affiliate.
And therefore, a small percentage (i.e. affiliate rake) of the profit/loss the new user makes will go to the affiliate, regardless of whether the affiliate has an account in new user's investment or not.
This allows users to have earnings regardless of whether they have investments.

### Changes in Investments Values (Global Update)
An investment's value will be updated daily and can fluctuate in both directions (increase/decrease).
A percentage (rake) of profit/loss a user makes when the value changes will be absorbed by the rake user.

### Deposit (Restricted to admin)
When a user decides to invest an amount, the administrator will create an account for the user and deposit the equivalent value into that particular account.

### Withdrawal (Restricted to admin)
When a user decides to cash out their investment, the administrator will withdraw the equivalent value from the user's account and pay that amount back to the user

### Transfer
A user can also transfer amount from their account in a specific investment to another user's account. Currently, transfers are restricted between two accounts in a single investment.
Transfers made between accounts in different investments will be implemented in the future

### Adding New Investments (Restricted to admin)
An administrator can add new investments to the platform. Each investment is attributed by a name, description, currency, rake and affiliate rake

### Transaction Rollback (Restricted to admin)
An administrator can rollback a specific transaction using a unique transaction event id


## Technical Implementation

### Database Design 
![image](https://user-images.githubusercontent.com/8964380/55244394-7ad4c280-5217-11e9-959a-8ac7e73dc891.png)

#### Investment Table
+ **investment_id** : unique identifier for a particular investment
+ **investment_name** : unique name of the investment (two investments are not allowed to have the same name)
+ **description** : further description about the investment
+ **created_by** : username of user who created the investment
+ **creation_date** : timestamp indicating when the investment was created
+ **currency** : currency the investment is held in (e.g. CLAM, BTC, ETH)

#### Control Table
The control table contains global configurations associated with each investment (e.g interest rates)
+ **investment_id** : identifier of the investment
+ **rake** : percentage of profit/loss earned by a user that is taken as rake
+ **affiliate_rake** : percentage of rake that is earned by an affiliate
+ **fx_rake** : percentage of amount that is taken as rake when users convert value of a certain investment for another

#### User Table
+ **username** : unique username of the user
+ **password** : hashed password of the user
+ **level** : 0 - admin, 1 - normal user
+ **last_login** : timestamp for when the user last logged into the system
+ **email** : email of the user
+ **email_verify_key** : unique key appended to the verification link sent to the user
+ **email_verify_flag** : flag which indicates whether the user has verified their email or not (users are not allowed to login without verifying their email address)
+ **email_expire** : timestamp indicating when the verification link expires
+ **affiliate** : username of the affiliate (i.e. user whose referral code was used)


#### Account Table
A user can hold multiple accounts (one in each investment)
+ **account_id** : unique identifier for each account
+ **username** : holder of the account
+ **description** : description indicating the account level (investment account, user account, rake account)
+ **account_type** : debit or credit
+ **ledger_account** : asset, liability, equity, etc ...
+ **investment_id** : investment which the account is associated to (e.g. if a user has an account in bitcoin, the investment_id will be that of bitcoin )
+ **account_level** : 0 - user account , 1 - investment account , 2 - rake account, 3 - fx account

#### Transactions Table
Transaction table logs all transaction events that have occured on the system, each transaction event is identified transaction_event_id
A transaction event can involve multiple transactions.
+ **transaction_id** : unique identifier for the transaction record
+ **account_id** : identifier of the account involved in the transaction
+ **created_by** : initiator of the transaction
+ **time** : timestamp indicating when the transaction occured
+ **transaction type** : indicates the type of transaction (eg. deposit, withdrawal, global update, transfer, etc...)
+ **memo** : additional information about the transaction
+ **amount** : amount of the transaction ; negative amount refers to credit transaction and positive amount refers to a debit transaction
+ **transaction_event_id** : unique identifier for the transaction event
+ **investment_id** : investment associated with the transaction


#### Mining Address
This table contains the public address of the miners associated with a specific investment
+ **address** :address on the associated blockchain
+ **investment_id** : identifier of the investment


#### Exchange Rate
This table records the timestamped exchange rates between two currencies
+ **rate_id** : identifier of the exchange rate
+ **date** : timestamp indicating when the exchange rate was recorded
+ **from_currency** : source currency
+ **to_currency** : target currency
+ **rate** : how much of to_currency is equivalent to one unit of from_currency
