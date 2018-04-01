# **Schema Information**

[![](https://i.imgur.com/SnZX6Jg.png)](https://camo.githubusercontent.com/a98823b8a1ff3ae7947df8538019f4bac063a74d/68747470733a2f2f692e696d6775722e636f6d2f536e5a58364a672e706e67?"target=_blank")

## User
* `id` PK int 
* `first_name` string not_null
* `last_name` string not_null
* `email` string not_null unique
* `buying_power` int not_null
* `password_digest` string not_null unique
* `session_token` string not_null

## Asset
* `id` PK int FK >- Watchlist.asset_id
* `symbol` string not_null unique
* `name` string not_null
* `description` string 
* `ceo` string 
* `industry` string 
* `num_employees` int 
* `year_founded` int 
* `headquarters` string 
* `latestPrice` float not_null

## Fill
* `id` PK int 
* `asset_id` FK >- Asset.id
* `portfolio_id` FK >- Portfolio.id
* `price` float not_null
* `size` int not_null
* `side` string not_null
* `timestamp` timestamp not_null

## Watchlist 
* `id` PK int
* `user_id` int FK >- User.id
* `asset_id` int


## Portfolio
* `id` PK int 
* `user_id` int FK >- User.id
* `value` float not_null 

# **Bonus**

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

