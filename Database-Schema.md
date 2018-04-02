[![](https://i.imgur.com/YEFO3R9.png)](https://camo.githubusercontent.com/d8ed8e59d2b1d310eb9ff79f039d249493d4542c/68747470733a2f2f692e696d6775722e636f6d2f5945464f3352392e706e67)

## User
* `id` PK int 
* `first_name` string not_null
* `last_name` string not_null
* `email` string not_null unique
* `buying_power` int not_null
* `password_digest` string not_null unique
* `session_token` string not_null

## Portfolio
* `id` PK int 
* `user_id` int FK >- User.id not_null
* `value` float not_null (probably can remove, it is the sum of holdings)
* `holdings` json not_null (the key is an asset id, the value is the size of holding or number of shares owned)

## Watchlist 
* `id` PK int
* `user_id` int FK >- User.id not_null
* `asset_id` array FK >- Asset.id not_null (but can be empty)

## Fill
* `id` PK int 
* `asset_id` FK >- Asset.id
* `portfolio_id` FK >- Portfolio.id
* `price` float not_null 
* `size` (number of shares) int not_null
* `side` (buy/sell) string not_null
* `timestamp` timestamp not_null

## Asset
* `id` PK int 
* `symbol` string not_null unique
* `name` string not_null
* `description` string 
* `ceo` string 
* `num_employees` int 
* `year_founded` int 
* `headquarters` string 
* `latestPrice` float not_null

# **Bonus - !WIP**

## Collections 
Collections are essentially "tags," which can be used to display asset index pages. 

### CollectionJoin
* id PK int 
* asset_id 
* collection_id

### Collection
* id PK int 
* name string 

## PriceHistory 
While the final details of these tables are to be determined, I've noted a few important items to track in order to display live charts. 

### HistoricalPrice (five minute intervals)
Used to populate 1D/1W charts.

### HistoricalPrice (daily intervals)
Used to populate 1M/3M/1Y charts. 

### HistoricalPrice (weekly intervals)
Used to populate 5Y chart. 

