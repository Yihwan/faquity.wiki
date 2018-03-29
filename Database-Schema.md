# Schema Information


[![](https://i.imgur.com/3sTztl7.png)](https://camo.githubusercontent.com/f48ac5e628a8ca6f07b2282e2960be1668cf0a50/68747470733a2f2f692e696d6775722e636f6d2f3373547a746c372e706e67)

## User
* id PK int
* first_name string
* last_name string
* email string
* buying_power int 
* password_digest string
* session_token string

## Asset
* id PK int
* symbol string 
* name string 
* description string 
* ceo string 
* industry string 
* num_employees int 
* year_founded int 
* hq_location string 
* watchlist_id int FK >- Watchlist.id
* collection_id int FK >- Collection.id

## DailySharePriceHistory 
* id PK int
* asset_id FK >- Asset.id
* price float 
* daily_timestamp timestamp

## Watchlist 
* id PK int
* user_id int FK >- User.id

## Portfolio
* id PK int 
* user_id int FK >- User.id
* value int

## Share
* id PK int 
* asset_id FK >- Asset.id
* portfolio_id int FK >- Portfolio.id
* latestPrice float 

## Collection
* id PK int 
* name string 
